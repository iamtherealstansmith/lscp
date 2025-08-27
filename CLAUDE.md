# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

The **M&D Local Sourcing & Compliance Platform (LSCP)** is a Progressive Web Application designed for Murray & Dickson Construction Group to optimize procurement operations through geolocation-based supplier discovery and B-BBEE compliance tracking.

**Key Business Goals:**
- Reduce material sourcing delays by 60% and logistics costs by 25%
- Automate B-BBEE procurement tracking with 90%+ document validity coverage
- Onboard 200+ local SMEs and increase local spend by 40% within 12 months
- Brand Colors: Primary Blue `#004A96`, Secondary Orange `#F39500`

## Development Commands

### Project Setup
```bash
# Initialize React 18+ with TypeScript and Vite
npm create vite@latest lscp-frontend -- --template react-ts
cd lscp-frontend
npm install

# Backend setup with Node.js and Express
mkdir lscp-backend
cd lscp-backend
npm init -y
npm install express typescript @types/node @types/express ts-node nodemon
npm install prisma @prisma/client
npx prisma init

# Database setup (PostgreSQL with PostGIS)
# Install PostGIS extension on PostgreSQL 15+
CREATE EXTENSION IF NOT EXISTS postgis;
```

### Common Development Commands
```bash
# Frontend
npm run dev              # Start development server
npm run build           # Build for production
npm run preview         # Preview production build
npm run lint            # Run ESLint
npm run test            # Run unit tests
npm run test:coverage   # Run tests with coverage (target: 90%+)
npm run test:e2e        # Run E2E tests with Playwright

# Backend
npm run dev             # Start with nodemon
npm run build          # Compile TypeScript
npm run start          # Start production server
npm run prisma:migrate # Run database migrations
npm run prisma:generate # Generate Prisma client
npm run prisma:seed    # Seed database with test data
npm run test:integration # Run API integration tests

# Quality checks (must pass before deployment)
npm run lint:fix       # Auto-fix linting issues
npm run format         # Format with Prettier
npm run audit          # Security audit
npm run typecheck      # TypeScript type checking
```

## Technical Architecture

### Core Technology Stack

**Frontend:**
- React 18+ with TypeScript 5+ (functional components only)
- Redux Toolkit + RTK Query for state management
- Material-UI (MUI) v5+ for UI components
- Google Maps JavaScript API for geospatial features
- Vite for build tooling
- PWA with Workbox for offline capability

**Backend:**
- Node.js 20+ LTS with Express.js 4.18+
- PostgreSQL 15+ with PostGIS extension for spatial data
- Prisma 5+ ORM (raw SQL only for complex spatial queries)
- Redis 7+ for caching and session management
- JWT authentication with Passport.js
- AWS S3 for document storage

### Key System Components

1. **Authentication System**
   - JWT-based with 8-hour session (7-day with "Remember Me")
   - Role-based access control (SITE_TEAM, SITE_SUPERVISOR, PROCUREMENT_OFFICER, PROJECT_MANAGER, ADMIN)
   - Rate limiting: 5 login attempts per 15 minutes
   - Integration with M&D Active Directory (if available)

2. **Geo-Spatial Engine**
   - PostGIS spatial queries with ST_DWithin for performance
   - Google Maps integration for interactive supplier discovery
   - 5-100km configurable search radius
   - Real-time distance calculations and route optimization

3. **Supplier Management**
   - Comprehensive compliance tracking with automated expiry alerts
   - B-BBEE level monitoring (Levels 1-8, EME, QSE)
   - Document management with version control
   - Performance scoring system

4. **RFQ Workflow System**
   - Multi-supplier quote requests with comparison matrix
   - Approval routing based on amount thresholds (R50,000 limit for supervisors)
   - WhatsApp Business API integration for instant communication
   - Decision documentation for audit trails

5. **Analytics Dashboard**
   - Real-time spend analysis with B-BBEE classification
   - Compliance reporting for audits and tenders
   - Supplier performance metrics
   - Predictive analytics for demand forecasting

### Database Schema Patterns

All tables must include audit fields:
```sql
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
created_by UUID REFERENCES users(id),
updated_by UUID REFERENCES users(id),
is_deleted BOOLEAN DEFAULT FALSE,
deleted_at TIMESTAMP NULL
```

Critical indexes for performance:
```sql
CREATE INDEX idx_suppliers_location ON suppliers USING GIST(coordinates);
CREATE INDEX idx_suppliers_active ON suppliers(is_active, is_deleted);
CREATE INDEX idx_rfq_project_site ON rfq(project_site_id, created_at);
```

### Integration Points

1. **RIB BuildSmart ERP**
   - REST API with OAuth 2.0
   - Daily supplier master sync
   - Real-time purchase order routing
   - Data mapping: `lscp.supplierId` → `buildsmart.vendor.code`

2. **Google Maps Platform**
   - Maps JavaScript API for interactive interface
   - Places API for location validation
   - Distance Matrix API for route calculations
   - Daily quota: 25,000 requests

3. **External Services**
   - WhatsApp Business API for supplier communication
   - AWS SES for email notifications
   - Government APIs (CSD, CIDB) for compliance verification

## Security & Compliance Requirements

### MANDATORY Security Measures
- JWT tokens with secure httpOnly cookies
- bcrypt password hashing (salt rounds >= 12)
- TLS 1.3 minimum for all connections
- AES-256 encryption for PII at rest
- Rate limiting on all public endpoints
- Input validation with Zod schemas
- POPIA-compliant data handling

### Performance Requirements (SLA)
- Authentication: < 500ms
- Map-based searches: < 2 seconds
- Supplier profile loading: < 1 second
- Report generation: < 10 seconds
- 99.5% uptime during business hours
- Support 500+ concurrent users

## Testing Requirements

### Coverage Targets
- Unit tests: 90% minimum
- Integration tests: 80% minimum  
- E2E tests: 100% of critical paths

### Testing Frameworks
- Frontend: Jest + React Testing Library
- Backend: Jest + Supertest
- E2E: Playwright (Chrome, Safari, Edge)
- Load testing: Artillery.io (500 concurrent users)

## Development Workflow

### Phase-based Implementation (24 weeks total)

**Phase 1: Foundation (Weeks 1-8)**
- Authentication system with role-based access
- Database schema with PostGIS
- Core UI with M&D branding
- Basic API endpoints

**Phase 2: Core Features (Weeks 9-16)**
- Supplier management and onboarding
- Google Maps integration
- RFQ creation and management
- Document upload and compliance tracking

**Phase 3: Integration (Weeks 17-24)**
- RIB BuildSmart ERP integration
- Analytics dashboard implementation
- Mobile PWA optimization
- Performance and security hardening

### Code Quality Standards
- ESLint with Airbnb TypeScript config
- Prettier for consistent formatting
- Husky pre-commit hooks
- Cyclomatic complexity < 10 per function
- Function length < 50 lines
- JSDoc for all public functions

## Important Notes

- **Mobile-First Design**: All interfaces must work perfectly on mobile devices
- **Offline Capability**: Core features must work with cached data (48-hour cache)
- **B-BBEE Priority**: Compliance features are critical for business success
- **Local Sourcing**: Geo-spatial features are core to reducing logistics costs
- **Khula Nathi Philosophy**: "Grow With Us" - focus on community supplier development

## Deployment Configuration

### Infrastructure (AWS)
- ECS Fargate for containerized services
- RDS PostgreSQL with Multi-AZ for high availability
- S3 for document storage with CloudFront CDN
- CloudWatch for monitoring and logging
- Blue-green deployment strategy

### CI/CD Pipeline
- GitHub Actions for automated testing
- Security scanning with npm audit and Snyk
- Automated deployment to staging on main branch
- Manual approval for production deployment