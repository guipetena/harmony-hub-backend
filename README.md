# Harmony Hub — Backend

API REST do marketplace de músicos e estabelecimentos.

## Stack

- **Fastify** + **TypeScript**
- **Prisma ORM** + **PostgreSQL**
- **Zod** para validação
- **JWT** para autenticação
- **bcryptjs** para senhas

---

## Pré-requisitos

- Node.js 20+
- PostgreSQL rodando localmente (ou via Docker)

---

## Setup local

```bash
# 1. Instalar dependências
cd backend
npm install

# 2. Copiar e preencher variáveis de ambiente
cp .env.example .env
# Edite .env com sua DATABASE_URL e JWT_SECRET

# 3. Criar banco e rodar migrations
npm run db:migrate

# 4. Gerar client do Prisma
npm run db:generate

# 5. Seed inicial (dados de exemplo)
npm run db:seed

# 6. Rodar em desenvolvimento
npm run dev
```

Servidor disponível em `http://localhost:3333`

---

## Variáveis de ambiente

| Variável | Descrição |
|---|---|
| `DATABASE_URL` | URL de conexão PostgreSQL |
| `JWT_SECRET` | Segredo para assinar tokens JWT |
| `JWT_EXPIRES_IN` | Expiração do token (ex: `7d`) |
| `PORT` | Porta do servidor (padrão: `3333`) |
| `NODE_ENV` | `development` ou `production` |

---

## Endpoints

### Auth
| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| POST | `/auth/register` | Público | Cadastro |
| POST | `/auth/login` | Público | Login |
| GET | `/auth/me` | Autenticado | Dados do usuário logado |

### Artists
| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| GET | `/artists` | Público | Busca artistas (filtros: city, state, musicalStyle, priceRange) |
| GET | `/artists/:id` | Público | Perfil completo do artista |
| GET | `/artists/me/profile` | ARTIST | Meu perfil |
| POST | `/artists/me/profile` | ARTIST | Criar perfil |
| PUT | `/artists/me/profile` | ARTIST | Editar perfil |
| POST | `/artists/me/medias` | ARTIST | Adicionar mídia |
| DELETE | `/artists/me/medias/:mediaId` | ARTIST | Remover mídia |

### Availability
| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| GET | `/availability` | ARTIST | Listar disponibilidades |
| POST | `/availability` | ARTIST | Criar disponibilidade |
| PUT | `/availability/:id` | ARTIST | Atualizar disponibilidade |
| DELETE | `/availability/:id` | ARTIST | Remover disponibilidade |

### Establishments
| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| GET | `/establishments/me` | ESTABLISHMENT | Meu perfil |
| POST | `/establishments/me` | ESTABLISHMENT | Criar perfil |
| PUT | `/establishments/me` | ESTABLISHMENT | Editar perfil |

### Booking Requests
| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| GET | `/bookings` | Autenticado | Listar solicitações (artista: recebidas / estabelecimento: enviadas) |
| POST | `/bookings` | ESTABLISHMENT | Criar solicitação |
| PATCH | `/bookings/:id/status` | Autenticado | Atualizar status |

> **WhatsApp** só é retornado quando o status é `ACCEPTED`.

Status possíveis:
- `ACCEPTED` / `REJECTED` — apenas o artista
- `COMPLETED` / `CANCELLED` — apenas o estabelecimento

### Reviews
| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| GET | `/reviews/artist/:artistId` | Público | Avaliações do artista |
| POST | `/reviews` | ESTABLISHMENT | Criar avaliação (requer booking COMPLETED) |

---

## Deploy (Railway / Render)

1. Crie um serviço PostgreSQL na plataforma
2. Configure as variáveis de ambiente
3. Para Railway, basta apontar para este repositório — o Dockerfile é detectado automaticamente
4. Rode as migrations em produção: `npx prisma migrate deploy`

---

## Estrutura de pastas

```
backend/
├── prisma/
│   ├── schema.prisma       # Models do banco
│   └── seed.ts             # Dados iniciais
└── src/
    ├── app.ts              # Entry point Fastify
    ├── prisma/client.ts    # Singleton do Prisma
    ├── lib/jwt.ts          # Helper JWT
    ├── shared/errors.ts    # Classes de erro
    ├── middlewares/
    │   └── auth.middleware.ts
    └── modules/
        ├── auth/
        ├── artists/
        ├── establishments/
        ├── availability/
        ├── booking-requests/
        └── reviews/
```
