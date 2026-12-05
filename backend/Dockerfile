FROM node:24-alpine
RUN apk upgrade --no-cache
WORKDIR /app
COPY package.json ./
COPY package-lock.json ./
RUN npm ci 
COPY . .
EXPOSE 5001
CMD ["npm","start"] 