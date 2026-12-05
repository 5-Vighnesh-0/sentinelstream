# Dashboard: build with Node, serve the static files with Nginx on port 3000.
FROM node:24-alpine@sha256:8a32c8cf649a49915a66e81e7a609223c708d0adabf288ee3f4077d765542f85 AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --ignore-scripts
COPY index.html vite.config.js ./
COPY src src
RUN npm run build

FROM nginx:1.31-alpine@sha256:7fc0fb4af7bf006aeb31aea88069976060f8f0a0a86b667126742cc17f4e31ae
# nginx only serves files: drop curl (and libcurl) instead of patching them; brotli-libs stays (freetype needs it).
# shortcut: these upgrades unpin single packages; remove each once a Dependabot digest bump ships brotli >= 1.2.1 and libexpat >= 2.10.0.
RUN apk del --no-cache curl && apk upgrade --no-cache brotli-libs libexpat
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 3000
