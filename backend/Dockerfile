# Stage 1: Build
FROM node:18-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .

# Stage 2: Production
FROM node:18-alpine
WORKDIR /app
COPY --from=build /app .

# สร้าง logs dir และตั้งค่า Healthcheck ตามโจทย์ [cite: 102, 103]
RUN mkdir -p logs
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://localhost:3000/api/demo || exit 1

CMD ["node", "server.js"]
