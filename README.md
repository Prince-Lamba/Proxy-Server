# Proxy Server with Rate Limiting and Redis Caching

A high-performance **Node.js reverse proxy server** implementing **Redis caching, in-memory caching, and rate limiting** to improve performance and protect backend services.

This project demonstrates core backend concepts including **proxy architecture, caching strategies, middleware design, and performance optimization**.

---

# Features

## Reverse Proxy

- Forwards client requests to target server
- Returns responses transparently
- Acts as intermediary between client and backend

---

## Rate Limiting

Limits requests per client IP to prevent abuse.

Configurable:

- Time window
- Request limit
- Expiry cleanup

Returns **HTTP 429** when exceeded.

---

## Redis Cache

Production-grade caching using Redis.

Benefits:

- Faster response times
- Reduced backend load
- Distributed caching support
- Automatic expiry using TTL

---

## In-Memory Cache

Local server caching for quick access.

Benefits:

- Ultra-fast access
- Reduced network calls
- Automatic cleanup

---

# Architecture

```
Client
  │
  ▼
Proxy Server (Express)
  │
  ├── Rate Limiter
  ├── Cache Layer
  │     ├── Redis Cache
  │     └── Memory Cache
  │
  ▼
Target Server
```

---

# Project Structure

```
proxy-server/
│
├── components/
│   ├── cache.js
│   ├── redisCache.js
│   ├── rate-limiter.js
│   └── fetch-from-server.js
│
├── index.js
├── test-server.js
├── package.json
├── .env.example
└── README.md
```

---

# Tech Stack

- Node.js
- Express.js
- Redis
- HTTP module

---

# Setup

## 1. Clone repository

```
git clone https://github.com/Prince-Lamba/Proxy-Server.git
cd Proxy-Server
```

---

## 2. Install dependencies

```
npm install
```

---

## 3. Configure environment

Create `.env` file:

```
TARGET_HOST=localhost
TARGET_PORT=5000

TIME_LIMIT=20
REQUEST_LIMIT=10
EXPIRY_TIME=300

CACHE_EXPIRY=30
CLEAN_UP_TIME=10

REDIS_URL=redis://127.0.0.1:6379
```

---

## 4. Start Redis

```
redis-server
```

---

## 5. Start test backend server

```
node test-server.js
```

Runs on:

```
http://localhost:5000
```

---

## 6. Start proxy server

```
node index.js
```

Runs on:

```
http://localhost:3000
```

---

# Usage

Request:

```
http://localhost:3000/api/data
```

First request → fetched from backend  
Subsequent requests → served from cache

---

# Example

Without cache:

```
~5000 ms
```

With cache:

```
~5 ms
```

---

# Concepts Demonstrated

- Reverse proxy implementation
- Redis caching
- In-memory caching
- Rate limiting
- Express middleware architecture
- Backend performance optimization

---

# Real-World Use Cases

- API Gateway
- Reverse Proxy
- Backend caching layer
- Microservices middleware