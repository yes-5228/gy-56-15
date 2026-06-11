FROM node:20-alpine

ARG NPM_REGISTRY=https://registry.npmmirror.com

WORKDIR /app

COPY package.json package-lock.json* ./
RUN npm config set registry "${NPM_REGISTRY}" \
    && npm install

COPY . .

EXPOSE 5173
CMD ["npm", "run", "dev"]
