# PRESTO — Gestión de Préstamos

Sistema web para administrar la cartera de préstamos de una empresa: clientes, préstamos con cronograma de cuotas, cobros, refinanciaciones, simulaciones, reportes (PDF/Excel) y auditoría de cambios. Multiempresa, con roles `ADMIN` y `COBRADOR` (el cobrador solo ve sus clientes y préstamos).

## Stack

- Next.js 16 (App Router) + React 19 + TypeScript
- Prisma 6 + PostgreSQL (Neon)
- Tailwind CSS + shadcn/ui
- Despliegue en Vercel (cada push a `main` despliega a producción)

## Desarrollo local

Requisitos: Node.js 22+.

```bash
npm ci
# crear .env con las variables de abajo
npm run dev
```

### Variables de entorno

| Variable | Uso |
|---|---|
| `DATABASE_URL` | Conexión a Postgres con pooler (Neon "pooled") |
| `DIRECT_URL` | Conexión directa, la usan las migraciones |
| `JWT_SECRET` | Firma de los tokens de sesión |
| `NEXT_PUBLIC_APP_URL` | URL pública (enlaces de los correos) |
| `BREVO_API_KEY`, `BREVO_SENDER_EMAIL` | Envío de correos (bienvenida y recuperación de contraseña) |
| `SEED_ADMIN_EMAIL`, `SEED_ADMIN_PASSWORD`, `SEED_EMPRESA_NOMBRE` | Solo para `npm run seed` |

Para desarrollar conviene usar una rama de Neon (por ejemplo `dev`) y no la base de producción.

## Base de datos y migraciones

El historial de `prisma/migrations` está aplicado en producción. Para cambiar el schema:

1. Editar `prisma/schema.prisma`.
2. Generar la migración comparando con el schema anterior, sin tocar la base:
   ```bash
   npx prisma migrate diff --from-schema-datamodel <schema anterior> --to-schema-datamodel prisma/schema.prisma --script > prisma/migrations/<fecha>_<nombre>/migration.sql
   ```
3. Revisar el SQL y aplicarlo con `npx prisma migrate deploy`, primero en la rama de desarrollo y después en producción.

No usar `prisma migrate dev` contra bases compartidas: si detecta diferencias ofrece resetear la base.

Si un cambio de schema lo necesita el código nuevo, la migración se aplica en producción **antes** de hacer push a `main`.

## Convenciones

- **Fechas** (`src/lib/fechas.ts`): los vencimientos y fechas de inicio son fechas de calendario guardadas a las 00:00 UTC; "hoy", "este mes" y los rangos de cobros se calculan en `America/Asuncion`.
- **Auditoría** (`src/utils/auditoria.ts`): todo alta, cambio o baja pasa por `auditCreate` / `auditUpdate` / `auditDelete`, que guardan el cambio y su registro en la misma transacción.
- **Alcance por empresa** (`src/lib/scope.ts`): toda consulta se filtra por la empresa del usuario y, si es cobrador, por sus propios registros.
- **Límites** (`src/lib/limites.ts`): tope de montos y de cantidad de cuotas.

## Scripts

| Comando | Descripción |
|---|---|
| `npm run dev` | Servidor de desarrollo |
| `npm run build` | Build de producción |
| `npm run lint` | ESLint |
| `npm run seed` | Crea la empresa y el usuario administrador inicial |
| `npm run seed:demo` | Carga datos de demostración |
