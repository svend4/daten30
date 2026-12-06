# daten30 - Dynamic Hub Portal
## Microservices Architecture for Termux & Mobile/Desktop Platforms

**Version:** 1.0  
**Status:** Production-Ready for Mobile & Desktop  
**Platforms:** Android (Termux), Linux Server, macOS, Windows  
**Last Updated:** January 2026  
**License:** MIT  
**Components:** 7 services + Flutter UI + 3 deployment scenarios

---

## 🎯 Executive Overview

**daten30** is a comprehensive microservices platform demonstrating modern distributed application architecture. It supports three deployment scenarios from simple education demos to enterprise production, all running on constrained devices (Android via Termux) or traditional servers.

The platform uses a **skeleton + plugin architecture** where:
- **Skeleton:** Service Registry + UI framework (Flutter)
- **Plugins:** Independent microservices that register themselves dynamically
- **Communication:** RESTful APIs + Message Bus for event-driven architecture

### Key Capabilities
- ✅ Service discovery and auto-registration
- ✅ Dynamic UI generation from JSON schemas
- ✅ Plugin architecture (add services without redeploying)
- ✅ Message bus for inter-service communication
- ✅ Works on Android Termux (200MB RAM)
- ✅ Scales to production (500MB+ systems)
- ✅ 9+ comprehensive documentation files
- ✅ Full GitHub Actions CI/CD support

---

## 🎨 Three Deployment Scenarios

### Scenario 1: Demo-App (Educational)

**For:** Beginners, learning microservices concepts

**Architecture:**
```
┌──────────────────────┐
│   Flutter App        │
│  (Static UI)         │
└──────────┬───────────┘
           │
      ┌────┴────┐
      │          │
   ┌──▼──┐  ┌──▼──┐
   │User │  │Order │
   │Svc  │  │Svc   │
   └─────┘  └─────┘
```

**Services:** 3 (User, Product, Order)  
**Complexity:** ⭐  
**Setup Time:** 5 minutes  
**RAM:** ~100MB  
**Features:** Basic API endpoints, static UI  

**Quick Start:**
```bash
pkg install python git -y
pip install flask flask-cors
git clone https://github.com/svend4/daten30.git
cd daten30/demo-app/backend-flask
python user_service.py &
python product_service.py &
python order_service.py &
```

---

### Scenario 2: Hub Portal (Recommended) ⭐

**For:** Most developers, MVP, Termux production

**Architecture:**
```
┌────────────────────────────────────┐
│   Flutter Hub App                  │
│  (Dynamic UI from JSON schemas)    │
└────────────────┬───────────────────┘
                 │
         ┌───────▼────────┐
         │ Service        │
         │ Registry       │
         │ (Port 5000)    │
         └───────┬────────┘
                 │
     ┌───────────┼───────────┐
     │           │           │
  ┌──▼──┐  ┌──▼──┐  ┌──▼──┐
  │Prod │  │Wthr │  │Crpt │
  │Svc  │  │Svc  │  │Svc  │
  └─────┘  └─────┘  └─────┘
     │           │           │
     └───────────┼───────────┘
                 │
         ┌───────▼────────┐
         │ Message Bus    │
         │ (Port 5999)    │
         └────────────────┘
```

**Services:** 7 (2 infrastructure + 5 plugin microservices)
- **Registry:** Service discovery and UI schema management
- **Message Bus:** Pub/Sub event system
- **Product Service:** Catalog management
- **Weather Service:** Real-time weather data
- **Crypto Service:** Cryptocurrency prices
- **News Service:** News aggregation
- **Task Service:** Task management

**Complexity:** ⭐⭐  
**Setup Time:** 10 minutes  
**RAM:** ~200MB  
**Production-ready:** ⚠️ (suitable for MVP)

**Key Features:**
- Dynamic service discovery
- Auto-registering plugins
- JSON-defined UI schemas
- Event-driven architecture
- Health checks and monitoring
- Scalable to 10+ services

**Quick Start:**
```bash
# Install dependencies
pkg install python git sqlite jq -y
pip install flask flask-cors requests

# Clone and setup
git clone https://github.com/svend4/daten30.git
cd daten30/hub-portal

# Start all services
bash scripts/start-all.sh

# Check health
bash scripts/health-check.sh

# Access UI (if connected to desktop)
# http://127.0.0.1:5000
```

**Add New Service:**
```bash
# 1. Create service directory
mkdir hub-portal/microservices/my-service
cd hub-portal/microservices/my-service

# 2. Copy template from existing service
cp ../product-service/product_service.py my_service.py

# 3. Modify configuration
nano my_service.py
# Change: port, service_id, endpoints

# 4. Run service
python my_service.py &

# 5. Verify registration
curl http://127.0.0.1:5000/api/services | jq
```

---

### Scenario 3: Production (Enterprise)

**For:** High-load systems, commercial deployments

**Technology Stack:**
```
┌────────────────────────────────────┐
│   React / Vue Frontend             │
│  (CDN Distributed)                 │
└────────────────┬───────────────────┘
                 │
     ┌───────────▼────────────┐
     │ Nginx / Load Balancer  │
     └───────────┬────────────┘
                 │
     ┌───────────▼────────────────────┐
     │ Microservices (Containerized)  │
     │                                │
     │  ├─ FastAPI services           │
     │  ├─ Background workers (Celery)│
     │  └─ Scheduled tasks            │
     └───────────┬────────────────────┘
                 │
     ┌───────────▼────────────────────┐
     │ Infrastructure Layer           │
     │                                │
     │  ├─ PostgreSQL (Primary DB)    │
     │  ├─ Redis (Cache + Sessions)   │
     │  ├─ MongoDB (Document Store)   │
     │  ├─ RabbitMQ (Message Queue)   │
     │  └─ Elasticsearch (Search)     │
     └────────────────────────────────┘
     
Monitoring:
├─ Prometheus (Metrics)
├─ Grafana (Visualization)
└─ ELK Stack (Logging)

Orchestration:
├─ Docker (Containerization)
├─ Kubernetes (Orchestration)
└─ Helm (Package Management)
```

**Services:** 15+  
**Complexity:** ⭐⭐⭐⭐  
**Setup Time:** 30+ minutes  
**RAM:** 500MB+  
**Production-ready:** ✅ (full enterprise features)

**Core Technologies:**
- **Backend:** FastAPI, Django, Node.js options
- **Frontend:** React, Vue, Angular
- **Databases:** PostgreSQL, MongoDB, Redis
- **Message Broker:** RabbitMQ, Kafka
- **Background Jobs:** Celery, Bull
- **Monitoring:** Prometheus, Grafana, ELK
- **Orchestration:** Kubernetes, Docker Swarm
- **CI/CD:** GitHub Actions, GitLab CI, Jenkins

**Quick Start:**
```bash
# Prerequisites
sudo apt install docker docker-compose nginx -y

# Clone repository
git clone https://github.com/svend4/daten30.git
cd daten30

# Build and start
docker-compose -f docker-compose.prod.yml up -d

# Check services
docker-compose ps

# View logs
docker-compose logs -f

# Access application
# Frontend:   https://yourdomain.com
# Backend:    https://api.yourdomain.com
# Admin:      https://admin.yourdomain.com
```

---

## 🚀 Platform Comparison

| Feature | Demo-App | Hub Portal | Production |
|---|---|---|---|
| **Complexity** | ⭐ | ⭐⭐ | ⭐⭐⭐⭐ |
| **Services** | 3 | 7 | 15+ |
| **Setup Time** | 5 min | 10 min | 30+ min |
| **RAM** | 100MB | 200MB | 500MB+ |
| **Disk** | 50MB | 150MB | 1GB+ |
| **Database** | In-memory | SQLite | PostgreSQL + others |
| **Service Registry** | ❌ | ✅ | ✅ |
| **Dynamic UI** | ❌ | ✅ | ✅ |
| **Message Bus** | ❌ | ✅ | ✅ (RabbitMQ) |
| **Monitoring** | ❌ | ⚠️ | ✅ |
| **Kubernetes** | ❌ | ❌ | ✅ |
| **For Learning** | ✅ | ✅ | ❌ |
| **Production-ready** | ❌ | ⚠️ | ✅ |
| **Cost** | $0 | $0 | $100+/mo |

---

## 📚 Comprehensive Documentation (9 Files)

| Document | Purpose | Lines | Audience |
|---|---|---|---|
| [DEVELOPER_GUIDE.md](DEVELOPER_GUIDE.md) | Complete methodology | 1,768 | Developers |
| [DYNAMIC_HUB_METHODOLOGY.md](DYNAMIC_HUB_METHODOLOGY.md) | Hub Portal design | 1,556 | Architects |
| [TERMUX_QUICK_START.md](TERMUX_QUICK_START.md) | Copy-paste setup | 342 | All |
| [TERMUX_SETUP_GUIDE.md](TERMUX_SETUP_GUIDE.md) | Detailed guide | 823 | Termux users |
| [CHEATSHEET.md](CHEATSHEET.md) | Command reference | 614 | All |
| [PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md) | File organization | 756 | Developers |
| [FLUTTER_APPS_COMPARISON.md](FLUTTER_APPS_COMPARISON.md) | UI comparison | 541 | Mobile devs |
| [GITHUB_ACTIONS_GUIDE.md](GITHUB_ACTIONS_GUIDE.md) | CI/CD setup | 523 | DevOps |
| [BUILD_HUB_APP.md](BUILD_HUB_APP.md) | App building | 263 | Mobile devs |

**Total:** 7,186 lines of documentation

---

## 🛠️ Core Concepts

### Service Discovery
Microservices automatically register with the Service Registry on startup:
```json
{
  "id": "product-service",
  "port": 5001,
  "name": "Product Management",
  "endpoints": ["/api/products", "/api/categories"],
  "schema": {
    "ui": "product-list",
    "fields": ["name", "price", "stock"]
  }
}
```

### Dynamic UI Generation
Flutter app requests UI schemas from Registry and renders dynamically:
```json
{
  "widget": "ListView",
  "children": [
    {
      "widget": "ProductCard",
      "data": {"name": "Product", "price": 99.99}
    }
  ]
}
```

### Plugin Architecture
Add new services by simply running them - no app redeployment needed:
```bash
# Launch new microservice
python my_service.py &

# Service auto-discovers Registry and registers
# UI automatically shows new service tiles
# That's it! No app rebuild.
```

### Message Bus (Event-Driven)
Services communicate asynchronously via Pub/Sub:
```python
# Publish event
bus.publish("order.created", {"order_id": 123})

# Subscribe to events
@bus.on("order.created")
def handle_order(event):
    send_notification(event["order_id"])
```

---

## 📱 Flutter Application

### Features
- Material Design 3 UI
- Dynamic widget generation from JSON
- Auto-refresh service list (30 seconds)
- Offline fallback cache
- Error handling and retries
- Responsive layout (phone/tablet)
- Dark mode support

### Build Instructions
```bash
# Prerequisites
flutter pub get

# Build APK
flutter build apk --release

# Build Web
flutter build web

# Build Linux
flutter build linux

# Install on device
adb install build/app/outputs/flutter-apk/app-release.apk
```

---

## 🔧 Configuration

### Hub Portal Config (`config.json`)
```json
{
  "registry": {
    "port": 5000,
    "database": "registry.db",
    "health_check_interval": 30
  },
  "message_bus": {
    "port": 5999,
    "max_subscribers": 100
  },
  "services": {
    "product": {"port": 5001, "enabled": true},
    "weather": {"port": 5002, "enabled": true},
    "crypto": {"port": 5003, "enabled": true}
  }
}
```

### Environment Variables (`.env`)
```bash
# Service configuration
REGISTRY_HOST=127.0.0.1
REGISTRY_PORT=5000
MESSAGE_BUS_HOST=127.0.0.1
MESSAGE_BUS_PORT=5999

# Database
DATABASE_URL=sqlite:///registry.db

# Logging
LOG_LEVEL=INFO
LOG_FILE=/var/log/daten30.log

# Features
ENABLE_HEALTH_CHECK=true
HEALTH_CHECK_INTERVAL=30
```

---

## 📊 API Examples

### Service Discovery
```bash
# List all registered services
curl http://127.0.0.1:5000/api/services | jq

# Response:
{
  "services": [
    {
      "id": "product-service",
      "name": "Products",
      "port": 5001,
      "status": "healthy"
    },
    {
      "id": "weather-service",
      "name": "Weather",
      "port": 5002,
      "status": "healthy"
    }
  ]
}
```

### Product Service
```bash
# Get products
curl http://127.0.0.1:5001/api/products | jq

# Create product
curl -X POST http://127.0.0.1:5001/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "name": "New Product",
    "price": 99.99,
    "stock": 100
  }' | jq
```

### Message Bus
```bash
# Publish event
curl -X POST http://127.0.0.1:5999/api/publish \
  -H "Content-Type: application/json" \
  -d '{
    "event": "product.created",
    "data": {"product_id": 123}
  }' | jq

# Subscribe to events
curl -N http://127.0.0.1:5999/api/subscribe?event=product.*
```

---

## 🎓 Learning Paths

### Path 1: Microservices Fundamentals (Beginner)
1. Read `DEVELOPER_GUIDE.md` sections 1-3
2. Run Demo-App scenario
3. Understand 3 basic services
4. Try modifying service code
5. Experiment with API calls

### Path 2: Advanced Architecture (Intermediate)
1. Study `DYNAMIC_HUB_METHODOLOGY.md`
2. Deploy Hub Portal on Termux
3. Add custom microservice
4. Build Flutter UI with custom widgets
5. Implement event-driven communication

### Path 3: Production Deployment (Advanced)
1. Read all documentation
2. Deploy Production scenario locally
3. Configure Kubernetes
4. Set up monitoring
5. Implement CI/CD pipeline
6. Scale to 1000+ requests/sec

---

## 🧪 Testing

### Unit Tests
```bash
# Test microservices
pytest tests/unit/ -v

# Test services individually
python -m unittest services.product_service.tests
```

### Integration Tests
```bash
# Full integration test
bash scripts/test-integration.sh

# Test Registry and plugins
bash scripts/test-registry.sh
```

### Load Testing
```bash
# Load test with 100 concurrent users
locust -f tests/loadtest.py -u 100 -r 10 --run-time 5m
```

---

## 🚢 Deployment

### Termux Deployment
```bash
# 1. Install Termux
# Download from F-Droid

# 2. Install dependencies
pkg update && pkg upgrade -y
pkg install python git sqlite -y
pip install flask flask-cors requests

# 3. Clone and run
git clone https://github.com/svend4/daten30.git
cd daten30/hub-portal
bash scripts/start-all.sh

# 4. Keep terminal open or use screen
# screen -S daten30
# bash scripts/start-all.sh
# Press Ctrl-A then D to detach
```

### Docker Deployment
```bash
# Build containers
docker-compose build

# Start services
docker-compose up -d

# Check health
docker-compose ps

# View logs
docker-compose logs -f backend
```

### Kubernetes Deployment
```bash
# Apply manifests
kubectl apply -f k8s/

# Check deployment
kubectl get pods
kubectl get svc

# Scale service
kubectl scale deployment product-service --replicas 3

# View logs
kubectl logs -f deployment/product-service
```

---

## 🔐 Security

### API Security
- ✅ JWT authentication (bearer tokens)
- ✅ Rate limiting per endpoint
- ✅ CORS configuration
- ✅ Request validation
- ✅ Error handling (no sensitive data in errors)

### Data Security
- ✅ Encryption in transit (HTTPS/TLS)
- ✅ Encryption at rest (optional)
- ✅ SQL injection prevention
- ✅ Input sanitization
- ✅ Audit logging

### Network Security
- ✅ Firewall rules
- ✅ Network isolation
- ✅ VPN support
- ✅ DDoS protection (optional)
- ✅ WAF integration

---

## 📊 Monitoring & Observability

### Health Checks
```bash
# Check Registry health
curl http://127.0.0.1:5000/health

# Check specific service
curl http://127.0.0.1:5001/health

# Full service status
bash scripts/health-check.sh
```

### Metrics
- Request latency (p50, p95, p99)
- Error rate and types
- Service availability
- Database query times
- Message queue depth

### Logging
- Application logs (stdout)
- Access logs (HTTP)
- Error logs (exceptions)
- Audit logs (admin actions)
- Database logs (queries)

---

## 🎯 Use Cases

### Educational
- Learn microservices architecture
- Understand service discovery
- Practice API design
- Learn async communication
- Try DevOps on a device

### Prototyping
- Quickly build MVP
- Test architecture
- Validate APIs
- Try new technologies
- Prove concepts

### Production
- Run lightweight services
- Scale to multiple machines
- Handle high concurrency
- Monitor system health
- Deploy updates safely

---

## 📄 License

MIT License - See LICENSE file

---

## 🌟 Project Philosophy

**daten30** demonstrates:
- **Simplicity:** Start simple, grow complex
- **Flexibility:** Works on phones AND servers
- **Education:** Learn production patterns
- **Practicality:** Useful, not just theoretical
- **Scalability:** From 100MB to production
- **Community:** Open to contributions

---

**daten30 v1.0** - Dynamic Hub Portal with Microservices  
*Last Updated: January 2026*  
*Status: Production-Ready*  
*License: MIT*

**Choose your deployment scenario and start building!** 🚀
