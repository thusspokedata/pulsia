# Backend Pulsia para la Pi (aarch64). Imagen Bun multi-arch (arm64 ok).
# El contexto de build es la RAÍZ del monorepo (para acceder a shared/ + backend/).
FROM oven/bun:1 AS build

WORKDIR /app

# Manifiestos primero (cache de capas). Bun exige todos los manifests de los
# workspaces para validar el lockfile congelado. El filtro excluye a Expo/React
# Native del install; la SPA web sí se instala porque se compila en esta etapa.
COPY package.json bun.lock ./
COPY shared/package.json shared/package.json
COPY backend/package.json backend/package.json
COPY web/package.json web/package.json
COPY mobile/package.json mobile/package.json
COPY tsconfig.base.json ./
RUN bun install --frozen-lockfile --filter '!@pulsia/mobile'

COPY shared shared
COPY backend backend
COPY web web

# Vite, esbuild y las demás herramientas de la SPA quedan en esta etapa.
RUN cd web && bun run build

FROM oven/bun:1 AS runtime

WORKDIR /app

# drizzle-kit es dependencia de producción porque aplica las migraciones en el
# arranque. Los workspaces web/mobile no se instalan en la imagen final.
COPY package.json bun.lock ./
COPY shared/package.json shared/package.json
COPY backend/package.json backend/package.json
COPY web/package.json web/package.json
COPY mobile/package.json mobile/package.json
COPY tsconfig.base.json ./
RUN bun install --frozen-lockfile --production \
    --filter '@pulsia/backend' --filter '@pulsia/shared'

COPY shared shared
COPY backend backend
COPY --from=build /app/web/dist /app/web/dist

# qpdf para descifrar PDFs de ECG protegidos con contraseña.
RUN apt-get update && apt-get install -y --no-install-recommends qpdf && rm -rf /var/lib/apt/lists/*

# Correr como usuario no-root (la imagen oven/bun trae el usuario "bun").
RUN chown -R bun:bun /app
USER bun

WORKDIR /app/backend
EXPOSE 8787

# Migrar el esquema + seed (idempotente: usuario por defecto + catálogo) + arrancar.
# La DB se espera vía depends_on healthy en el compose.
CMD ["sh", "-c", "bun run db:migrate && bun run db:seed && bun run start"]
