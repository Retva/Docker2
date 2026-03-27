FROM node:alpine

WORKDIR /time-app

COPY package*.json .

RUN npm install

COPY . .

EXPOSE 5000
#порт взяли из файла index.mjs

CMD ["npm", "run", "dev"]