FROM node:18-alpine
WORKDIR /app
COPY src/package*.json ./
RUN npm ci --only=production || (npm init -y && npm install express mongodb --production)
COPY src ./
ENV PORT=3000
EXPOSE 3000
CMD ["node", "app.js"]
