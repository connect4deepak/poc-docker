# syntax=docker/dockerfile:1

# ---------- Builder stage ----------
FROM node:18-alpine AS builder
WORKDIR /app

# Install dependencies based on package.json files
COPY package*.json ./
RUN npm ci

# Copy source files
COPY . ./

# ---------- Runtime stage ----------
FROM node:18-alpine AS runtime
WORKDIR /app

# Copy only the needed artifacts from the builder stage
COPY --from=builder /app/package*.json ./
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/server.js ./server.js

EXPOSE 3000
CMD ["node", "server.js"]
