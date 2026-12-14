# API image. Build from the repo root:
#   docker build -f apps/api/Dockerfile -t shop-api .
# Holds the compiled API, the SQL migrations and the DB setup scripts, with
# production dependencies only. Runs as the unprivileged "node" user.

FROM node:22-alpine AS build
WORKDIR /repo
RUN corepack enable
# Manifests first, so the dependency layer is cached until they change.
COPY pnpm-lock.yaml pnpm-workspace.yaml package.json .npmrc* ./
COPY apps/api/package.json apps/api/
COPY packages/shared/package.json packages/shared/
COPY apps/web/package.json apps/web/
# Skip postinstall here: shared's sources are not copied yet.
RUN pnpm install --frozen-lockfile --filter api... --ignore-scripts
COPY tsconfig.base.json ./
COPY packages/shared packages/shared
COPY apps/api apps/api
RUN pnpm --filter @shop/shared build && pnpm --filter api build
# A self-contained folder: api + its prod dependencies + built @shop/shared.
RUN pnpm --filter api deploy --prod --legacy /out \
 && rm -rf /out/src /out/test /out/tsconfig*.json /out/*.tsbuildinfo \
      /out/Dockerfile /out/eslint.config.mjs /out/drizzle.config.ts /out/nest-cli.json

FROM node:22-alpine AS runtime
ENV NODE_ENV=production
WORKDIR /app
COPY --from=build --chown=node:node /out ./
USER node
EXPOSE 3000
HEALTHCHECK --interval=10s --timeout=3s --retries=5 \
  CMD node -e "fetch('http://127.0.0.1:'+(process.env.PORT||3000)+'/health').then(r=>process.exit(r.ok?0:1),()=>process.exit(1))"
CMD ["node", "dist/main.js"]
