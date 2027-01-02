FROM node:22 AS builder

WORKDIR /application

COPY package.json package-lock.json .
RUN npm ci

COPY . .

RUN SESSION_SECRET=build-time-placeholder-not-a-real-secret npm run build

FROM node:22-slim AS runner

WORKDIR /application

COPY --from=builder /application/package.json .
COPY --from=builder /application/node_modules ./node_modules
COPY --from=builder /application/.next ./.next
COPY --from=builder /application/next.config.ts .
COPY --from=builder /application/tsconfig.json .

EXPOSE 3000

CMD ["npm", "start"]
