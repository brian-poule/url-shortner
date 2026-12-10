# URL Shortener | System Design & DevOps


## Overview
[URL Shortener System Architecture](images/cache-aside.png)

A containerised URL shortening service built with Python, Flask, PostgreSQL and Redis. This project explores multi-service architecture, caching strategies, container orchestration and API rate limiting.

The application converts long URLs into compact Base62 identifiers and uses Redis to reduce database queries during redirects.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application logic |
| Flask | REST API |
| PostgreSQL | Persistent URL storage |
| Redis | Caching and rate limiting |
| Docker | Containerisation |
| Docker Compose | Multi-container orchestration |
| Base62 | Short-code generation |

## System Architecture

The application consists of three independent services communicating through a Docker Compose network.

```mermaid
flowchart LR
    A[Client] --> B[Flask API]
    B --> C[Redis]
    B --> D[PostgreSQL]
    D --> E[Persistent Volume]
```

- **Flask:** Processes incoming HTTP requests.
- **PostgreSQL:** Stores URL mappings as the source of truth.
- **Redis:** Provides fast lookups and request counters.
- **Docker Compose:** Manages networking, service dependencies and container lifecycle.

## Cache-Aside Architecture

![Cache-Aside Architecture](./images/cache-aside.png)

The application implements a cache-aside pattern for URL redirection.

1. A client requests a shortened URL.
2. Flask checks Redis for the original URL.
3. On a cache hit, the application immediately returns an HTTP 302 redirect.
4. On a cache miss, the application retrieves the URL from PostgreSQL.
5. The retrieved mapping is stored in Redis for subsequent requests.

This reduces unnecessary database queries and improves redirect performance while maintaining PostgreSQL as the source of truth.

## Key Features

### Base62 Encoding

Database IDs are converted into compact, URL-safe identifiers using digits, lowercase letters and uppercase letters.

| Database ID | Short Code |
|---|---|
| 1 | 1 |
| 10 | a |
| 61 | Z |
| 62 | 10 |
| 3844 | 100 |

Using unique database IDs avoids collisions between generated short codes.

### Redis-Based Rate Limiting

Implemented a Python decorator to restrict excessive requests to the URL creation endpoint.

- Tracks requests by client IP address.
- Enforces a configured threshold of 10 requests.
- Uses Redis increment and expiration operations.
- Applies a 60-second counter expiration.
- Returns HTTP 429 when the limit is exceeded.

### Container Orchestration

- Isolated application, database and cache containers.
- DNS-based service discovery.
- Health-based startup dependencies.
- Environment variable configuration.
- Persistent PostgreSQL storage.
- Lightweight container images.
- Internal communication between backend services.

## Project Structure

```text
url-shortner/
├── app/
│   ├── app.py
│   ├── Dockerfile
│   ├── init.sql
│   └── requirements.txt
├── images/
│   └── cache-aside.png
├── docker-compose.yaml
└── README.md
```

## Getting Started

### Prerequisites

- Docker
- Docker Compose
- Git

### Clone the Repository

```bash
git clone https://github.com/brian-poule/url-shortner.git
cd url-shortner
```

### Build and Start the Application

```bash
docker compose config
docker compose up --build -d
```

### Verify Container Status

```bash
docker compose ps
```

### Check Application Health

```bash
curl http://localhost:5000/health
```

Expected response:

```json
{
  "status": "healthy"
}
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/shorten` | Create a shortened URL |
| GET | `/<short_code>` | Redirect to the original URL |
| GET | `/health` | Check API availability |

### Create a Short URL

```bash
curl -X POST http://localhost:5000/shorten \
  -H "Content-Type: application/json" \
  -d '{"url":"https://example.com"}'
```

Example response:

```json
{
  "short_code": "1",
  "short_url": "http://localhost:5000/1"
}
```

### Test Redirection

```bash
curl -I http://localhost:5000/1
```

Expected response:

```text
HTTP/1.1 302 FOUND
Location: https://example.com
```

## Testing and Validation

| Test | Expected Behaviour |
|---|---|
| Container startup | All three services running |
| API health check | HTTP 200 |
| URL creation | HTTP 201 |
| URL redirection | HTTP 302 |
| Unknown short code | HTTP 404 |
| Cache hit | URL retrieved from Redis |
| Cache miss | URL retrieved from PostgreSQL |
| Cache repopulation | Mapping restored in Redis |
| Rate limit exceeded | HTTP 429 |

### Cache Miss Testing

Remove an existing cached mapping:

```bash
docker compose exec redis redis-cli DEL 1
```

Request the shortened URL again:

```bash
curl -I http://localhost:5000/1
```

Inspect the application logs:

```bash
docker compose logs web --tail 10
```

The application should retrieve the mapping from PostgreSQL and repopulate Redis, allowing subsequent requests to use the cache.

## Engineering Design Decisions

| Decision | Rationale | Trade-off |
|---|---|---|
| Redis caching | Reduce database queries | Additional service dependency |
| PostgreSQL | Durable storage and unique IDs | Potential database bottleneck |
| Base62 | Compact and deterministic identifiers | Predictable short codes |
| HTTP 302 | Retain control over redirects | Additional application traffic |
| Docker Compose | Reproducible local infrastructure | Limited multi-host orchestration |
| IP-based rate limiting | Reduce API abuse | Shared IPs and concurrency limitations |

## Future Improvements

- [ ] Implement automated unit and integration tests.
- [ ] Configure GitHub Actions CI/CD.
- [ ] Integrate Trivy vulnerability scanning.
- [ ] Implement atomic rate limiting with Redis Lua scripts.
- [ ] Configure cache expiration and eviction policies.
- [ ] Improve URL validation and error handling.
- [ ] Implement dependency-aware health checks.
- [ ] Replace the Flask development server with Gunicorn.
- [ ] Introduce Prometheus and Grafana monitoring.
- [ ] Provision AWS infrastructure using Terraform.
- [ ] Deploy using ECS Fargate, RDS and ElastiCache.

## Key Learning Outcomes

- Multi-service application architecture
- Docker networking and DNS-based service discovery
- Cache-aside design patterns
- Database persistence and Docker volumes
- REST API development
- Redis-based rate limiting
- Container health checks and startup dependencies
- Application troubleshooting and log analysis

## Cleanup

Stop all services while retaining database data:

```bash
docker compose down
```

Remove all containers and associated Compose-managed volumes:

```bash
docker compose down -v
```

**Warning:** Removing persistent volumes permanently deletes stored URL mappings.

## Acknowledgements

Developed as a hands-on learning project based on the URL Shortener System Design lab by Maximus Soares, focusing on practical DevOps and system design fundamentals.
