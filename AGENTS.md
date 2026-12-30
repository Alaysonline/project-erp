# College ERP (`project erp`)

- Stack: React + TypeScript + Vite + Tailwind + shadcn/ui (`frontend/`), Node + Express + TypeScript + Prisma (`backend/`), PostgreSQL + Redis + BullMQ (`infra/`).
- Validate all external inputs and request/response payloads with Zod.
- Never edit applied Prisma migrations by hand; always create new migrations via Prisma Migrate.
- Enforce auth + RBAC middleware on protected Express routes and keep secrets out of Git.
