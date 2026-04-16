# ShopScape


A production-ready microservices platform demonstrating modern DevOps practices through a real-world e-commerce system.

---

## 📋 Project Description

**EventSync** is a distributed e-commerce platform built with microservices architecture, event-driven messaging, and Kubernetes orchestration.

**What it does:**
- Users register/login → Browse products → Create orders → Receive notifications
- 5 independent .NET services communicate asynchronously via Kafka
- Centralized authentication with Keycloak (OAuth2/JWT)
- Automatic scaling, load balancing, and self-healing via Kubernetes
- Production-grade resilience patterns and monitoring

**Why this project:**
- Learn Kafka event-driven architecture at scale
- Master Kubernetes deployment, scaling, networking
- Implement resilience patterns (circuit breakers, retries, timeouts)
- Build complete CI/CD pipeline (Jenkins/GitHub Actions)
- Understand microservices communication & distributed systems

---

## 🏗️ System Architecture

```
External Traffic
      ↓
[Ingress/API Gateway]
      ↓
┌─────────────────────────────────────────────────┐
│  5 Microservices (.NET)                         │
│  ├── User Service (8001)                        │
│  ├── Product Service (8002)                     │
│  ├── Order Service (8003)                       │
│  ├── Notification Service (8004)                │
│  └── API Gateway (8000)                         │
└──────────────┬──────────────────────────────────┘
               ↓ (async via)
        ┌──────────────┐
        │   Kafka      │
        │  Event Bus   │
        └──────────────┘
               ↓ (auth)
        ┌──────────────┐
        │  Keycloak    │
        │  OAuth2/JWT  │
        └──────────────┘
```

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| **Language** | C# 12, .NET 8 |
| **Message Broker** | Apache Kafka 3.5+ |
| **Auth Server** | Keycloak 22+ |
| **Databases** | PostgreSQL 15, MongoDB 6 |
| **Orchestration** | Kubernetes |
| **Containerization** | Docker |
| **Resilience** | Polly |
| **Logging** | Serilog |
| **Monitoring** | Prometheus, Grafana |
| **CI/CD** | Jenkins / GitHub Actions |

---

## 🚀 How to Run

### Option 1: Docker Compose (Local Development)

**Fastest way to get started:**

```bash
# Clone
git clone https://github.com/yourusername/eventsync.git
cd eventsync

# Start all services
docker-compose up -d

# Check services
docker-compose ps

# Verify API Gateway is healthy
curl http://localhost:8000/health
```

**Services available at:**
- API Gateway: http://localhost:8000
- User Service: http://localhost:8001
- Product Service: http://localhost:8002
- Order Service: http://localhost:8003
- Notification Service: http://localhost:8004
- Keycloak: http://localhost:8080 (admin/admin)

**Stop services:**
```bash
docker-compose down
```

---

### Option 2: Kubernetes (Production-like)

```bash
# Start K8s cluster
minikube start --cpus=4 --memory=8192

# Deploy services
kubectl apply -k k8s/overlays/dev

# Check pods
kubectl get pods -n ecommerce-dev

# Port forward to API Gateway
kubectl port-forward svc/api-gateway 8000:80 -n ecommerce-dev

# View logs
kubectl logs -f deployment/user-service -n ecommerce-dev

# Scale a service
kubectl scale deployment/order-service --replicas=5 -n ecommerce-dev
```

---

### Option 3: .NET CLI (Active Development)

```bash
# Terminal 1: User Service
cd src/UserService && dotnet run

# Terminal 2: Product Service
cd src/ProductService && dotnet run

# Terminal 3: Order Service
cd src/OrderService && dotnet run

# Terminal 4: Notification Service
cd src/NotificationService && dotnet run

# Terminal 5: API Gateway
cd src/ApiGateway && dotnet run

# Still need dependencies (Kafka, PostgreSQL, MongoDB, Keycloak)
docker-compose up kafka postgresql mongodb keycloak -d
```

---

## 📁 Project Structure

```
eventsync/
├── src/                    # Application services
│   ├── UserService/
│   ├── ProductService/
│   ├── OrderService/
│   ├── NotificationService/
│   └── ApiGateway/
├── tests/                  # Unit, integration, E2E tests
├── k8s/                    # Kubernetes manifests
│   ├── base/
│   ├── overlays/dev/
│   └── overlays/prod/
├── ci-cd/                  # Jenkins, GitHub Actions
├── docs/                   # Architecture, guides
├── docker-compose.yml      # Local dev stack
├── global.json            # .NET version
├── EcommercePlatform.sln  # Solution file
└── README.md
```

---

## 📊 Quick API Examples

### Register User
```bash
curl -X POST http://localhost:8000/api/users/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "secure123",
    "name": "John Doe"
  }'
```

### Create Order
```bash
curl -X POST http://localhost:8000/api/orders \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "items": [{"productId": "prod-123", "quantity": 2}]
  }'
```

### Search Products
```bash
curl http://localhost:8000/api/products/search?q=laptop
```

---

## 🔑 Key Features

✅ **Event-Driven**: Async messaging via Kafka  
✅ **Microservices**: 5 independent .NET services  
✅ **Resilient**: Circuit breakers, retries, timeouts  
✅ **Secure**: OAuth2/JWT via Keycloak  
✅ **Scalable**: Auto-scaling, load balancing  
✅ **Observable**: Logging, metrics, distributed tracing  
✅ **Automated**: CI/CD pipeline  
✅ **Containerized**: Docker, K8s  

---

## 📚 Documentation

See `docs/` folder:
- **ARCHITECTURE.md** - System design & patterns
- **SETUP.md** - Environment setup
- **KAFKA-GUIDE.md** - Kafka concepts
- **K8S-DEPLOYMENT.md** - Kubernetes deployment
- **RESILIENCE-PATTERNS.md** - Polly patterns
- **API-DOCS.md** - API reference

---

## 🛡️ Resilience

**Application Level:**
- Circuit breakers prevent cascading failures
- Exponential backoff retries (1s, 2s, 4s)
- Timeout policies (5s default)
- Bulkhead isolation

**Infrastructure Level:**
- K8s restarts failed pods (liveness probes)
- Readiness probes prevent traffic to unhealthy pods
- Auto-scaling based on CPU/memory (HPA)
- Rolling updates (zero-downtime deployments)

---

## 💻 Common Commands

```bash
# Docker Compose
docker-compose up -d           # Start all
docker-compose logs -f         # View logs
docker-compose down            # Stop all
docker-compose restart         # Restart

# .NET CLI
dotnet build                   # Build
dotnet test                    # Run tests
dotnet run                     # Run service

# Kubernetes
kubectl get pods               # List pods
kubectl logs -f deployment/    # View logs
kubectl scale deployment/      # Scale
kubectl apply -k k8s/overlays/ # Deploy
```

---

## 🚀 Next Steps

1. **Clone & Run**: `docker-compose up`
2. **Check Health**: `curl http://localhost:8000/health`
3. **Read Docs**: `docs/ARCHITECTURE.md`
4. **Try APIs**: Use examples above
5. **Explore Code**: Start with `src/UserService`
6. **Learn Kafka**: See `docs/KAFKA-GUIDE.md`
7. **Deploy to K8s**: See `docs/K8S-DEPLOYMENT.md`

---

## 📝 License

MIT
