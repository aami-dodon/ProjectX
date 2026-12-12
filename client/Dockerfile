# Production image: Vite builds static files, nginx serves them.
# The Vite dev server (`npm run dev`) is for local development only and must
# never be published: it exposes /@fs/ and /@id/ to whoever can reach it.
FROM node:20-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --ignore-scripts
COPY . .
# VITE_* values are compiled into the bundle, so they are build arguments
ARG VITE_API_URL
ARG VITE_LOG_LEVEL=info
ENV VITE_API_URL=${VITE_API_URL} VITE_LOG_LEVEL=${VITE_LOG_LEVEL}
RUN npm run build

FROM nginxinc/nginx-unprivileged:1.27-alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 8080
