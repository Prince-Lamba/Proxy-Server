# Proxy Server

This is a simple proxy server that implements Request Forwarding, Rate Limiting & Caching to improve performance and protect backend services. This project demonstrates core backend concepts including proxy architecture, caching strategy, middleware design, and performance optimization.

# Project Functionality

#### Reverse Proxy

- Forwards the client requests to the main server
- Acts as intermediary between client and main server
- Caches responses to improve performance

#### IP Based Rate Limiting

- Limits the number of requests from a single IP Address.
- Prevents abuse of API by putting cooldown.

#### Caching

- Uses Redis to cache responses and serve them
- Improves response time
- Reduces backend load


# System Architecture

```mermaid
flowchart TD

Client["Client"]

Proxy["Proxy Server (Express)"]

RateLimiter["Rate Limiter"]

Redis["Redis Cache"]

Memory["Memory Cache"]

Target["Target Server"]


Client --> Proxy

Proxy --> RateLimiter

RateLimiter --> Redis

Redis --> Memory

Memory --> Target

Target --> Proxy

Proxy --> Client
```

# Tech Stack Used

- Javascript
- Node.js
- Express.js
- Redis

# Concepts Used

- Reverse Proxy
- Caching
- Rate limiting
- Middleware Design
- Performance Optimization

# Some Real-World Use Cases

- API Gateway
- Reverse Proxy
- Backend caching layer
- Microservices middleware


# Installation and Setup

#### 1. Clone repository

```
git clone https://github.com/Prince-Lamba/Proxy-Server.git
cd Proxy-Server
```

#### 2. Install dependencies

```
npm install
```

#### 3. Configure environment

Create `.env` file and add the details mentioned in the `.env.example`
For Example:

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
### Note : Make sure redis is up and running on the url

#### 5. Start test backend server

```
node test-server.js
```

Runs on:

```
http://localhost:5000
```

#### 6. Start proxy server

```
node index.js
```

Runs on:

```
http://localhost:3000
```

# Usage

Request:

```
http://localhost:3000/api/data
```

First request is fetched from backend and will take more time.
Subsequent requests are then served from cache, improving the response time.

# Demo Example

First request sent to the server (Response time : 5sec)

![](./Pictures/Request_1.png)

Second request sent to the server (Response time : 5ms)

![](./Pictures/Request_2.png)

Logs

![](./Pictures/Terminal.png)