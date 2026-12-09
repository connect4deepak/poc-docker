# ----------
# Builder stage
# ----------
FROM node:18-alpine AS builder
WORKDIR /app

# Install dependencies (only package.json needed for install)
COPY package.json package-lock.json* ./
RUN npm ci --only=production

# Copy source code
COPY . .

# ----------
# Runtime stage
# ----------
FROM node:18-alpine
WORKDIR /app

ENV NODE_ENV=production

# Copy only the compiled production files from builder
COPY --from=builder /app .

EXPOSE 3000
CMD ["node", "app/server.js"]
