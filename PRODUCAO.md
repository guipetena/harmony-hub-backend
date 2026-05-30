# Roteiro para Produção — Harmony Hub

Plataforma alvo: **Railway** (backend + PostgreSQL, ~$5/mês) + **Cloudflare Pages** (frontend, grátis).

---

## 🔴 Bloqueadores — não sobe sem isso

### Backend

- [ ] **CORS restrito**
  Hoje `origin: '*'` em `app.ts`. Trocar para o domínio real do frontend em produção.

- [ ] **Variáveis de ambiente no Railway**
  Configurar `DATABASE_URL`, `JWT_SECRET` (string longa e aleatória), `JWT_EXPIRES_IN`, `PORT`, `NODE_ENV=production` no painel do Railway.

- [ ] **`prisma migrate deploy` no startup**
  O Dockerfile precisa rodar `npx prisma migrate deploy && node dist/app.js` — não `prisma migrate dev`.
  Hoje o schema foi aplicado com `db push` (só para dev). Criar a migration definitiva:
  ```bash
  npx prisma migrate dev --name init_production
  ```

- [ ] **Rate limiting no auth**
  `POST /auth/login` e `POST /auth/register` sem limite estão abertos a brute force.
  Instalar `@fastify/rate-limit` e aplicar nos endpoints de auth (ex: 10 req/min por IP).

### Frontend

- [ ] **`VITE_API_URL` configurado**
  Criar `.env.production` com `VITE_API_URL=https://sua-api.railway.app`.
  Hoje faz fallback para `localhost:3333` — em produção não funciona.

- [ ] **Token expirado não faz logout**
  Em `src/lib/api.ts`, quando a API retornar `401`, limpar o localStorage e redirecionar para `/login`.
  ```ts
  if (res.status === 401) {
    clearAuth()
    window.location.href = '/login'
  }
  ```

- [ ] **Proteção de rotas (auth guard)**
  Qualquer pessoa acessa `/dashboard/musico` ou `/dashboard/estabelecimento` direto na URL sem estar logada.
  Criar um guard no `__root.tsx` ou nas rotas de dashboard que verifica `getStoredUser()` e redireciona.

---

## 🟡 Importantes — entram logo após subir

### Backend

- [ ] **Connection pooling no Prisma**
  Prisma abre uma conexão por request. Com tráfego real estoura o limite do Postgres e força upgrade de plano.
  Solução mais simples: adicionar `?connection_limit=5&pool_timeout=10` na `DATABASE_URL`, ou usar `@prisma/extension-accelerate`.

- [ ] **`estimatedBudget` de `Float` para `Int` (centavos)**
  `Float` para valores monetários gera inconsistência numérica (`1200.0000000001`).
  Trocar para `Int` armazenando centavos (ex: `120000` = R$ 1.200,00) ou `Decimal`.

- [ ] **Health check com DB**
  `GET /health` hoje retorna `{ok: true}` sem verificar o banco.
  Adicionar `await prisma.$queryRaw\`SELECT 1\`` para detectar falhas reais.

- [ ] **Logging estruturado**
  Fastify já loga em JSON. Configurar um agregador: **Logtail** (free tier generoso) ou **Sentry** para erros.

- [ ] **Upload real de mídia**
  `POST /artists/me/medias` recebe URL manual hoje. Em produção precisa de:
  1. Gerar presigned URL no **Cloudflare R2** (grátis até 10GB)
  2. Frontend faz upload direto para o R2
  3. Backend só salva a URL final

### Frontend

- [ ] **Tratamento global de erros de rede**
  Páginas de busca e perfil não têm fallback quando a API está fora — mostram tela em branco.
  Adicionar `errorComponent` nas rotas ou um toast global via `sonner` (já instalado).

- [ ] **Paginação na busca**
  `GET /artists` já retorna `total/page/limit` mas o front carrega tudo de uma vez.
  Adicionar botão "Carregar mais" ou scroll infinito.

- [ ] **Busca por texto habilitada**
  Campo de busca em `/buscar` está `disabled`. Precisa de suporte no backend (`artisticName ILIKE %query%`).

- [ ] **Fluxo de onboarding pós-cadastro**
  Após criar conta, artista vai pro dashboard sem ter criado o perfil artístico.
  `GET /artists/me/profile` retorna 404 e quebra o dashboard.
  Redirecionar para uma página de "complete seu perfil" se o perfil não existir.

- [ ] **SEO dinâmico nos perfis**
  Títulos e meta tags dos perfis de artistas precisam de SSR/prerender para o Google indexar.
  O projeto já tem `@cloudflare/vite-plugin` — configurar prerender nas rotas públicas.

---

## 🟢 Backlog — qualidade de vida

- [ ] **Refresh token / sessão persistente**
  JWT de 7 dias expira silenciosamente. Implementar refresh token ou aumentar validade com rotação.

- [ ] **Favoritos**
  Removido dos dashboards por falta de backend. Adicionar model `Favorite` no schema e endpoints.

- [ ] **Notificações em tempo real**
  Artista não sabe que recebeu uma solicitação sem recarregar. Implementar WebSocket (`@fastify/websocket`) ou polling curto (30s).

- [ ] **Busca por múltiplos estilos musicais**
  Hoje o filtro aceita só um estilo (`musicalStyle: string`). Trocar para array e usar `hasSome` no Prisma.

- [ ] **Slug do artista ao editar nome artístico**
  Já está implementado no service — mas o frontend ainda não tem tela de edição de perfil.

- [ ] **Testes**
  Zero cobertura em ambos os lados. Prioridade mínima: testes de integração nos fluxos de booking (criar → aceitar → completar → avaliar).

- [ ] **`available` como campo no perfil vs datas de disponibilidade**
  Hoje há dois sistemas paralelos: `ArtistProfile.available` (flag geral) e o model `Availability` (datas específicas). Decidir qual é a fonte de verdade e integrar no front.

---

## Infra — decisões tomadas

| Serviço | Plataforma | Custo estimado |
|---|---|---|
| Frontend | Cloudflare Pages (já configurado no projeto) | Grátis |
| Backend API | Railway Hobby | ~$5/mês |
| PostgreSQL | Railway (incluso no plano) | Incluso |
| Storage de mídia | Cloudflare R2 | Grátis até 10 GB |
| **Total MVP** | | **~R$ 25/mês** |

### Alertas de custo
- **Connection pooling**: sem configurar, tráfego acima de ~50 usuários simultâneos estoura as conexões do Postgres gratuito e força upgrade.
- **Imagens pelo servidor**: nunca servir uploads passando pelo Node.js. Upload direto para R2, backend só salva a URL.
- **Duas queries por busca**: `count + findMany` em todo `GET /artists`. Adicionar cache com `stale-while-revalidate` no front para reduzir carga.
