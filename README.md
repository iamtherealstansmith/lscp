# LSCP - Local Sourcing & Compliance Platform

## 🚀 Overview

The **Local Sourcing & Compliance Platform (LSCP)** is a cloud-native Progressive Web Application designed for Murray & Dickson Construction Group to revolutionize procurement operations through geolocation-based supplier discovery and automated B-BBEE compliance tracking.

### Key Features
- 📍 **Geo-spatial Supplier Discovery**: Find local suppliers within configurable radius
- 📊 **B-BBEE Compliance Tracking**: Automated monitoring with 90%+ document validity
- 📱 **Mobile-First Design**: Works offline with 48-hour data caching
- 🔄 **ERP Integration**: Seamless sync with RIB BuildSmart
- 📈 **Real-time Analytics**: Procurement insights and spend optimization

## 🏗️ Microservices Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Google Cloud Platform                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────┐   ┌──────────────────────────────┐      │
│  │ Cloud CDN   │──▶│   Cloud Load Balancer        │      │
│  └─────────────┘   └──────────┬───────────────────┘      │
│                               │                            │
│                    ┌──────────▼───────────┐               │
│                    │   API Gateway        │               │
│                    │   (Kong/Express)     │               │
│                    └──────────┬───────────┘               │
│                               │                            │
│        ┌──────────────────────┼──────────────────────┐   │
│        │                      │                       │   │
│  ┌─────▼──────┐  ┌──────────▼────────┐  ┌─────────▼──┐ │
│  │Auth Service│  │Supplier Service   │  │RFQ Service │ │
│  │(Cloud Run) │  │(Cloud Run)        │  │(Cloud Run) │ │
│  └────────────┘  └───────────────────┘  └────────────┘ │
│                                                          │
│  ┌──────────────┐  ┌─────────────────┐  ┌────────────┐ │
│  │Geospatial    │  │Analytics Service│  │Notification│ │
│  │Service       │  │(Cloud Run)      │  │Service     │ │
│  │(Cloud Run)   │  └─────────────────┘  │(Cloud Run) │ │
│  └──────────────┘                        └────────────┘ │
│                                                          │
│  ┌──────────────────────────────────────────────────┐   │
│  │         Data Layer                               │   │
│  ├──────────────┬────────────────┬─────────────────┤   │
│  │Cloud SQL     │ Memorystore    │ Cloud Storage  │   │
│  │(PostgreSQL   │ (Redis)        │ (Documents)    │   │
│  │ + PostGIS)   │                │                 │   │
│  └──────────────┴────────────────┴─────────────────┘   │
└─────────────────────────────────────────────────────────┘
```

## 🛠️ Technology Stack

### Frontend
- **React 18** with TypeScript 5
- **Material-UI v5** (M&D Brand Colors: #004A96, #F39500)
- **Redux Toolkit** + RTK Query
- **Google Maps API** for geospatial features
- **Vite** + PWA (Workbox for offline capability)

### Backend Microservices
- **Node.js 20 LTS** with Express.js
- **PostgreSQL 15** with PostGIS extension
- **Redis 7** for caching/sessions
- **Prisma 5** ORM
- **JWT** + Passport.js authentication

### Cloud Infrastructure (GCP)
- **Google Kubernetes Engine (GKE)** for orchestration
- **Cloud Run** for serverless microservices
- **Cloud SQL** for managed PostgreSQL
- **Memorystore** for managed Redis
- **Cloud Storage** for documents
- **Cloud Build** for CI/CD

## 📦 Project Structure

```
lscp/
├── frontend/                    # React PWA application
│   ├── src/
│   ├── public/
│   ├── Dockerfile
│   └── package.json
│
├── services/                    # Microservices
│   ├── api-gateway/            # Kong/Express gateway
│   ├── auth-service/           # Authentication & authorization
│   ├── supplier-service/       # Supplier management
│   ├── geospatial-service/     # PostGIS queries
│   ├── rfq-service/           # Quote management
│   ├── analytics-service/      # Reporting & dashboards
│   └── notification-service/   # Email/SMS/WhatsApp
│
├── infrastructure/             # IaC and deployment
│   ├── kubernetes/            # K8s manifests
│   ├── terraform/             # GCP infrastructure
│   └── docker-compose.yml     # Local development
│
├── shared/                     # Shared libraries
│   ├── types/                 # TypeScript interfaces
│   └── utils/                 # Common utilities
│
└── docs/                      # Documentation
    ├── api/                   # API documentation
    └── architecture/          # Architecture decisions
```

## 🚀 Getting Started

### Prerequisites
- Node.js 20+ LTS
- Docker & Docker Compose
- Google Cloud SDK
- PostgreSQL 15 (with PostGIS)
- Redis 7+

### Local Development Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/[your-username]/lscp.git
   cd lscp
   ```

2. **Install dependencies**
   ```bash
   # Install root dependencies
   npm install

   # Install service dependencies
   npm run install:all
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

4. **Start PostgreSQL with PostGIS**
   ```bash
   docker-compose up -d postgres
   ```

5. **Run database migrations**
   ```bash
   npm run prisma:migrate
   ```

6. **Start all services locally**
   ```bash
   docker-compose up
   ```

7. **Access the application**
   - Frontend: http://localhost:3000
   - API Gateway: http://localhost:8080
   - API Documentation: http://localhost:8080/docs

## 🧪 Testing

```bash
# Run all tests
npm test

# Unit tests with coverage
npm run test:unit

# Integration tests
npm run test:integration

# E2E tests
npm run test:e2e

# Test specific service
npm run test:service auth-service
```

## 📊 Performance Requirements

- **Authentication**: < 500ms response time
- **Map searches**: < 2 seconds
- **Supplier profiles**: < 1 second load time
- **Report generation**: < 10 seconds
- **Concurrent users**: 500+ supported
- **Uptime**: 99.5% during business hours

## 🔐 Security

- JWT authentication with 8-hour sessions
- bcrypt password hashing (12+ salt rounds)
- TLS 1.3 minimum for all connections
- AES-256 encryption for PII at rest
- Rate limiting: 5 login attempts per 15 minutes
- POPIA-compliant data handling

## 🚢 Deployment

### Deploy to Google Cloud Platform

1. **Build Docker images**
   ```bash
   npm run docker:build:all
   ```

2. **Push to Artifact Registry**
   ```bash
   npm run docker:push:all
   ```

3. **Deploy to GKE**
   ```bash
   npm run deploy:production
   ```

### CI/CD Pipeline

The project uses Google Cloud Build for continuous integration and deployment:

- **On PR**: Run tests, security scans, build validation
- **On merge to main**: Deploy to staging environment
- **On tag**: Deploy to production with approval

## 📈 Monitoring

- **Cloud Operations Suite** for logs and metrics
- **Uptime checks** for service availability
- **Error reporting** for exception tracking
- **Custom dashboards** for business metrics

## 🤝 Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## 📝 License

This project is proprietary software for Murray & Dickson Construction Group.

## 🆘 Support

For issues and questions:
- Create an issue in this repository
- Contact the development team
- Check the [documentation](./docs)

---

**Project Status**: 🟢 Active Development

**Target Launch**: Q1 2026

**Team**: Murray & Dickson Digital Transformation Team