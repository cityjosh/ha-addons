
FROM node:20-alpine
RUN apk add --no-cache git python3 make g++

WORKDIR /app
COPY package*.json ./

RUN npm install --omit=dev && npm install @whiskeysockets/baileys@latest
COPY . .


RUN chmod a+x /app/run.sh

EXPOSE 3000
CMD [ "/app/run.sh" ]