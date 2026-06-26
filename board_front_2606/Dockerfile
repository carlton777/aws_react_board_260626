# Dockerfile 예시
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
# host 0.0.0.0으로 Vite 개발 서버 실행
CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]
