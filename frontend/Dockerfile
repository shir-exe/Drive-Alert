# Stage 1: Build the React application
FROM node:18-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .
RUN mkdir -p public/models && wget -O public/models/face_landmarker.task https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/1/face_landmarker.task
RUN npm run build

# Stage 2: Serve using Nginx
FROM nginx:alpine

ENV API_PROXY_PASS=https://drivealert-backend-43588904687.europe-north1.run.app
ENV NGINX_ENVSUBST_FILTER=^API_PROXY_PASS$

COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/templates/default.conf.template

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
