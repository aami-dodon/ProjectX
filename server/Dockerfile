FROM node:22-alpine

WORKDIR /app

RUN apk add --no-cache openssl

COPY server/package*.json ./
COPY server/prisma ./prisma
RUN npm ci --omit=dev
RUN npx prisma generate

COPY server/src ./src
COPY server/public ./public

# The API runs as the unprivileged `node` user; it only writes its logs.
RUN mkdir -p /app/logs && chown node:node /app/logs

ENV NODE_ENV=production

EXPOSE 4000

USER node

CMD ["sh", "-c", "npx prisma migrate deploy && node src/index.js"]
