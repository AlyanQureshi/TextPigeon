FROM node:20-alpine
WORKDIR /app
# bcrypt is a native module; on arm64 (Pi 5) + alpine it may need to compile
RUN apk add --no-cache python3 make g++
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
ENV PORT=5000
EXPOSE 5000
CMD ["node", "index.js"]
