FROM node:alpine

WORKDIR /time-app

COPY package*.json .

RUN npm install

COPY . .

EXPOSE 8954
#порт взяли из файла vite.config.js

CMD ["npm", "run", "dev"]