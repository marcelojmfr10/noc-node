# 05-noc

NOC: monitorea servicios por cron, registra logs (archivo, Mongo, Postgres) y envía correos.

## Stack

- TypeScript 5.8.3
- Prisma 6.6.0
- Mongoose 8.13.2
- Jest 29.7.0

## Arquitectura

- Arquitectura limpia: `domain` (entidades, contratos, casos de uso) ← `infrastructure` (implementaciones) ← `presentation` (HTTP).
- Los datasources son intercambiables al componer `presentation/server.ts`.

### Estructura

| Ruta | Contenido |
|---|---|
| `src/domain/` | Entidad log, contratos y casos de uso (check, email) |
| `src/infrastructure/` | Datasources filesystem/Mongo/Postgres y repositorio |
| `src/presentation/` | Server, cron y email |
| `src/config/plugins/` | Env |
| `prisma/` | Modelo LogModel |

## Puesta en marcha

```bash
pnpm install
cp .env.template .env   # completar valores
npx prisma migrate dev
npx prisma generate
pnpm run dev
```

### Variables de entorno

Definidas a partir de `.env.template`:

- `PORT`
- `MAILER_SERVICE`
- `MAILER_EMAIL`
- `MAILER_SECRET_KEY`
- `PROD`
- `MONGO_URL`
- `MONGO_DB_NAME`
- `MONGO_USER`
- `MONGO_PASS`
- `POSTGRES_URL`
- `POSTGRES_USER`
- `POSTGRES_DB`
- `POSTGRES_PASSWORD`
- `DEBUG`
- `DOTENV_KEY`
- `PRISMA_QUERY_ENGINE_LIBRARY`
- `PRISMA_DISABLE_WARNINGS`
- `PRISMA_CLIENT_ENGINE_TYPE`
- `DOTENV_CONFIG_DEBUG`
- `PRISMA_QUERY_ENGINE_BINARY`
- `PRISMA_CLIENT_DATA_PROXY_CLIENT_VERSION`
- `PRISMA_CLIENT_GET_TIME`
- `NO_COLOR`

## Scripts

| Comando | Ejecuta |
|---|---|
| `pnpm run dev` | `tsnd --respawn --clear src/app.ts` |
| `pnpm run build` | `rimraf ./dist && tsc` |
| `pnpm start` | `npm run build && node dist/app.js` |
| `pnpm run docker:test` | `docker compose -f docker-compose.test.yml --env-file .env.test up -d` |
| `pnpm test` | `npm run docker:test && jest` |
| `pnpm run test:watch` | `npm run docker:test && jest --watch` |
| `pnpm run test:coverage` | `npm run docker:test && jest --coverage` |

## Notas

- `test` levanta contenedores con `docker-compose.test.yml` y `.env.test`.
- Correo requiere `MAILER_EMAIL` y `MAILER_SECRET_KEY`.
