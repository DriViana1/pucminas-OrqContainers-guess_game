ARG NODE_VERSION=18
ARG NGINX_VERSION=stable-alpine

# Estágio 1: compila o React
FROM node:${NODE_VERSION} AS build

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

# URL relativa: o NGINX encaminha /api/ para o backend
ARG REACT_APP_BACKEND_URL=/api

RUN npm run build

# Estágio 2: NGINX serve o build e faz o proxy reverso
FROM nginx:${NGINX_VERSION}

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/build /usr/share/nginx/html

EXPOSE 80
