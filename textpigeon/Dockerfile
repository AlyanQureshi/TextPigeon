FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
# CRA bakes REACT_APP_* vars into the bundle at build time (.env is excluded by .dockerignore)
ARG REACT_APP_STREAM_API_KEY
ENV REACT_APP_STREAM_API_KEY=$REACT_APP_STREAM_API_KEY
RUN npm run build

FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/build /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
