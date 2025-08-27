# LSCP Technical Requirements & Constraints
## Development Standards & Agent Handoff Guide

**Project:** M&D Local Sourcing & Compliance Platform (LSCP)  
**Version:** 1.0  
**Date:** 26 August 2025  
**Target Audience:** Coding Agents (Claude-Code, Gemini-CLI, etc.)

---

## 1. Mandatory Technical Stack

### Frontend Requirements
```typescript
// Required Stack
Framework: React 18+ with TypeScript 5+
State Management: Redux Toolkit + RTK Query
UI Library: Material-UI (MUI) v5+
Maps Integration: @googlemaps/react-wrapper
PWA: Workbox for service workers
Testing: Jest + React Testing Library
Build Tool: Vite with TypeScript preset

// Package Constraints
- NO class components (functional only with hooks)
- NO external state management libraries except Redux Toolkit  
- NO CSS frameworks except Material-UI
- NO direct DOM manipulation (React patterns only)
```

### Backend Requirements
```javascript
// Required Stack  
Runtime: Node.js 20+ LTS
Framework: Express.js 4.18+
Database: PostgreSQL 15+, Redis 7+
ORM: Prisma 5+ (NO raw SQL except for complex spatial queries)
Authentication: Passport.js with JWT strategy
File Upload: Multer with AWS S3 integration
API Documentation: Swagger/OpenAPI 3.0

// Architecture Constraints
- Microservices pattern with shared database
- RESTful APIs (NO GraphQL unless specifically required)
- Async/await patterns (NO callbacks or raw promises)
- Error handling middleware on ALL routes
- Input validation using Joi or Zod schemas
```

### Database Requirements
```sql
-- Required Schema Patterns
-- All tables must include these audit fields:
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
created_by UUID REFERENCES users(id),
updated_by UUID REFERENCES users(id),
is_deleted BOOLEAN DEFAULT FALSE,
deleted_at TIMESTAMP NULL

-- Spatial Data Requirements
-- Use PostGIS extension for all geolocation functionality
-- Supplier coordinates stored as geography(POINT, 4326)
-- Distance calculations using ST_DWithin for performance

-- Index Requirements (MANDATORY)
CREATE INDEX idx_suppliers_location ON suppliers USING GIST(coordinates);
CREATE INDEX idx_suppliers_active ON suppliers(is_active, is_deleted);
CREATE INDEX idx_rfq_project_site ON rfq(project_site_id, created_at);
```

---

## 2. Security & Compliance Constraints

### Authentication & Authorization
```javascript
// MANDATORY Security Implementation
const securityMiddleware = {
  // JWT Configuration
  jwtSecret: process.env.JWT_SECRET, // Min 32 characters
  jwtExpiration: '8h', // Working day session
  refreshTokenExpiration: '7d',
  
  // CORS Policy  
  corsOrigins: [
    'https://lscp.mdconstruction.co.za',
    'https://lscp-staging.mdconstruction.co.za'
  ],
  
  // Rate Limiting (STRICT)
  authRateLimit: '5 requests per 15 minutes', // Login attempts
  apiRateLimit: '100 requests per minute per user',
  publicRateLimit: '20 requests per minute per IP',
  
  // Required Headers
  helmetConfig: {
    contentSecurityPolicy: true,
    hsts: { maxAge: 31536000 },
    noSniff: true,
    xssFilter: true
  }
};
```

### POPIA Compliance Requirements
```javascript
// Data Handling Constraints (MANDATORY)
const popiaConstraints = {
  // Data Retention
  supplierDataRetention: '7 years after last transaction',
  auditLogRetention: '5 years from creation',
  documentRetention: '10 years (compliance requirement)',
  
  // Consent Management
  explicitConsent: 'Required for all supplier data processing',
  consentWithdrawal: 'Must be honored within 24 hours',
  dataPortability: 'Export functionality required',
  
  // Access Logging (MANDATORY)
  logAllAccess: true,
  logRetention: '2 years',
  anonymizeAfterRetention: true,
  
  // Encryption Requirements
  atRest: 'AES-256 for all PII fields',
  inTransit: 'TLS 1.3 minimum',
  keyRotation: 'Annual rotation mandatory'
};
```

### Error Handling Standards
```javascript
// MANDATORY Error Response Format
const errorResponse = {
  success: false,
  error: {
    code: 'VALIDATION_ERROR', // Standardized error codes
    message: 'User-friendly error message',
    details: 'Technical details for debugging',
    timestamp: new Date().toISOString(),
    requestId: 'uuid-v4-request-identifier',
    path: '/api/v1/suppliers'
  },
  // NEVER expose: stack traces, internal paths, database errors
};

// Required Error Categories
const errorCodes = {
  VALIDATION_ERROR: 400,
  AUTHENTICATION_ERROR: 401, 
  AUTHORIZATION_ERROR: 403,
  NOT_FOUND_ERROR: 404,
  RATE_LIMIT_ERROR: 429,
  INTEGRATION_ERROR: 502,
  SYSTEM_ERROR: 500
};
```

---

## 3. Performance & Scalability Constraints

### Response Time Requirements
```javascript
// MANDATORY Performance Targets (SLA)
const performanceTargets = {
  // API Response Times (95th percentile)
  authentication: '< 500ms',
  mapSearch: '< 2000ms',
  supplierLookup: '< 1000ms',
  documentUpload: '< 5000ms',
  reportGeneration: '< 10000ms',
  
  // Database Query Limits
  maxQueryTime: '3000ms', // Automatic timeout
  maxResultSet: 1000, // Pagination required above this
  maxBatchSize: 100, // For bulk operations
  
  // Caching Requirements (MANDATORY)
  supplierDataCache: '15 minutes',
  mapDataCache: '1 hour', 
  complianceDataCache: '30 minutes',
  staticContentCache: '24 hours'
};
```

### Scalability Architecture
```javascript
// Required Scaling Patterns
const scalingConstraints = {
  // Database Connection Pooling
  maxConnections: 20, // Per service instance
  connectionTimeout: '30s',
  idleTimeout: '10m',
  
  // Memory Management
  maxMemoryUsage: '512MB per service',
  heapSizeLimit: '400MB',
  gcOptimization: 'Required for production',
  
  // Concurrent User Support
  targetConcurrency: 500, // Simultaneous users
  maxRequestsPerUser: 10, // Concurrent requests
  
  // Horizontal Scaling
  autoScaling: 'CPU > 70% for 5 minutes',
  minInstances: 2, // High availability
  maxInstances: 10 // Cost control
};
```

---

## 4. Integration Specifications

### RIB BuildSmart ERP Integration
```javascript
// MANDATORY Integration Patterns
const erpIntegration = {
  // Connection Requirements
  protocol: 'REST API over HTTPS',
  authentication: 'OAuth 2.0 client credentials',
  timeout: '30 seconds',
  retryPolicy: '3 attempts with exponential backoff',
  
  // Data Sync Patterns
  supplierSync: {
    frequency: 'Daily at 2 AM',
    method: 'Full sync with delta detection',
    conflictResolution: 'ERP system as source of truth',
    errorHandling: 'Queue failed records for manual review'
  },
  
  // Purchase Request Routing
  prRouting: {
    realtime: true,
    validation: 'Full schema validation required',
    acknowledgment: 'Synchronous response required',
    fallback: 'Email notification if API fails'
  },
  
  // Required Data Mappings
  supplierMapping: {
    'lscp.supplierId': 'buildsmart.vendor.code',
    'lscp.legalName': 'buildsmart.vendor.name',
    'lscp.vatNumber': 'buildsmart.vendor.taxNumber',
    'lscp.bbbeeLevel': 'buildsmart.vendor.empowermentLevel'
  }
};
```

### Google Maps Integration
```javascript
// MANDATORY Maps Configuration
const mapsIntegration = {
  // API Key Management
  apiKey: process.env.GOOGLE_MAPS_API_KEY,
  keyRestrictions: {
    httpReferrers: ['*.mdconstruction.co.za'],
    apis: ['Maps JavaScript API', 'Places API', 'Geocoding API', 'Distance Matrix API']
  },
  
  // Usage Quotas & Limits
  dailyQuotaLimit: 25000, // Requests per day
  rateLimiting: '50 QPS', // Queries per second
  costOptimization: {
    enableCaching: true,
    cacheExpiry: '24 hours',
    batchRequests: true
  },
  
  // Required Features
  mapFeatures: {
    clustering: 'Required for > 50 suppliers',
    customMarkers: 'M&D branded supplier pins',
    infoWindows: 'Supplier summary on click',
    drawingTools: 'Area selection for bulk operations'
  }
};
```

---

## 5. Testing Requirements

### Testing Coverage Mandates
```javascript
// MANDATORY Testing Standards
const testingRequirements = {
  // Coverage Minimums
  unitTestCoverage: '90%', // Enforced by CI/CD
  integrationTestCoverage: '80%',
  e2eTestCoverage: '100% of critical paths',
  
  // Required Test Categories
  unitTests: {
    framework: 'Jest + React Testing Library',
    pattern: 'Co-located test files (*.test.ts)',
    mocking: 'All external dependencies must be mocked',
    assertions: 'Descriptive test names required'
  },
  
  integrationTests: {
    database: 'Test database with seed data',
    apis: 'All external API integrations',
    authentication: 'All auth workflows',
    fileUploads: 'Document upload scenarios'
  },
  
  e2eTests: {
    framework: 'Playwright',
    browsers: ['Chrome', 'Safari', 'Edge'],
    mobile: 'Android and iOS viewports',
    scenarios: 'All user workflows end-to-end'
  },
  
  // Performance Testing
  loadTesting: {
    tool: 'Artillery.io',
    scenarios: '500 concurrent users',
    duration: '10 minutes sustained load',
    acceptance: 'All response times within SLA'
  }
};
```

### Code Quality Standards
```javascript
// MANDATORY Code Quality Gates
const qualityStandards = {
  // Linting & Formatting
  eslint: 'Airbnb TypeScript config + custom rules',
  prettier: 'Enforced formatting, no exceptions',
  husky: 'Pre-commit hooks for linting and tests',
  
  // Code Complexity Limits
  cyclomaticComplexity: '< 10 per function',
  functionLength: '< 50 lines',
  parameterCount: '< 5 parameters',
  nestingDepth: '< 4 levels',
  
  // Documentation Requirements
  functionDocumentation: 'JSDoc for all public functions',
  apiDocumentation: 'OpenAPI 3.0 specification',
  readmeDocumentation: 'Setup and deployment guides',
  
  // Security Scanning
  dependencyScanning: 'npm audit on every build',
  secretScanning: 'No hardcoded credentials allowed',
  vulnerabilityScanning: 'Snyk integration required'
};
```

---

## 6. Deployment & DevOps Constraints

### CI/CD Pipeline Requirements
```yaml
# MANDATORY Pipeline Configuration (.github/workflows/deploy.yml)
name: LSCP Deployment Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  security-scan:
    runs-on: ubuntu-latest
    steps:
      - name: Security Audit
        run: |
          npm audit --audit-level high
          npx snyk test
          
  quality-gate:
    runs-on: ubuntu-latest
    steps:
      - name: Lint & Format Check
        run: |
          npm run lint
          npm run format:check
      - name: Test Coverage
        run: |
          npm run test:coverage
          # Fail if coverage < 90%
          
  build-test:
    runs-on: ubuntu-latest
    steps:
      - name: Unit Tests
        run: npm run test:unit
      - name: Integration Tests
        run: npm run test:integration
      - name: E2E Tests
        run: npm run test:e2e
        
  deploy:
    needs: [security-scan, quality-gate, build-test]
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to AWS
        run: |
          # Deployment scripts here
          # Blue-green deployment required
```

### Infrastructure as Code
```typescript
// MANDATORY Infrastructure Requirements (AWS CDK)
const infrastructureStack = {
  // Compute Resources
  compute: {
    service: 'ECS Fargate',
    cpu: '0.5 vCPU per service',
    memory: '1GB per service',
    autoScaling: {
      min: 2,
      max: 10,
      targetCPU: 70
    }
  },
  
  // Database Configuration
  database: {
    engine: 'PostgreSQL 15',
    instanceClass: 'db.t3.medium',
    multiAZ: true, // High availability required
    backupRetention: 30, // Days
    encryption: true
  },
  
  // Network Security
  networking: {
    vpc: 'Custom VPC with public/private subnets',
    securityGroups: 'Principle of least privilege',
    waf: 'AWS WAF with OWASP Top 10 rules',
    certificate: 'ACM SSL certificate required'
  },
  
  // Monitoring & Logging
  observability: {
    logging: 'CloudWatch Logs with structured logging',
    metrics: 'CloudWatch custom metrics',
    alerts: 'SNS notifications for critical issues',
    tracing: 'X-Ray distributed tracing'
  }
};
```

---

## 7. Agent Handoff Instructions

### Development Sequence (MANDATORY ORDER)
```markdown
## Phase 1: Foundation (Weeks 1-2)
1. **Project Setup**
   - Initialize React + TypeScript project with Vite
   - Configure ESLint, Prettier, Husky pre-commit hooks
   - Set up Material-UI theme with M&D colors (#004A96, #F39500)
   - Implement basic routing with React Router v6

2. **Authentication System**
   - Implement JWT-based authentication
   - Create login/logout components
   - Set up protected route wrapper
   - Add role-based access control

3. **Database Schema**
   - Set up PostgreSQL with Prisma ORM
   - Create all required tables with audit fields
   - Add PostGIS extension for spatial queries
   - Implement database seeding scripts

## Phase 2: Core Features (Weeks 3-4)
1. **Supplier Management**
   - Create supplier CRUD operations
   - Implement document upload with S3 integration
   - Add compliance document tracking
   - Build supplier search and filtering

2. **Map Integration**
   - Integrate Google Maps with custom markers
   - Implement geospatial supplier search
   - Add distance calculations and radius filtering
   - Create mobile-responsive map interface

## Phase 3: Workflows (Weeks 5-6)
1. **RFQ System**
   - Build RFQ creation and management
   - Implement multi-supplier quote requests
   - Add approval workflow routing
   - Create notification system

2. **Analytics Dashboard**
   - Implement spend tracking and categorization
   - Create B-BBEE compliance reporting
   - Add supplier performance metrics
   - Build exportable report generation

## Phase 4: Integration & Testing (Weeks 7-8)
1. **ERP Integration**
   - Implement RIB BuildSmart API integration
   - Add data synchronization workflows
   - Create error handling and retry logic
   - Build integration monitoring

2. **Testing & Deployment**
   - Achieve 90%+ test coverage
   - Complete E2E testing scenarios
   - Set up CI/CD pipeline
   - Deploy to staging environment
```

### Critical Success Factors
```markdown
## Non-Negotiable Requirements
1. **Mobile-First Design**: All interfaces must work perfectly on mobile devices
2. **Offline Capability**: Core features must work with cached data when offline
3. **Performance**: All API calls must complete within specified SLA times
4. **Security**: All user inputs must be validated and sanitized
5. **Accessibility**: WCAG 2.1 AA compliance required
6. **Documentation**: All code must be documented and deployment guides complete

## Common Pitfalls to Avoid
1. **Over-Engineering**: Focus on MVP features first, avoid premature optimization
2. **Tight Coupling**: Maintain loose coupling between frontend and backend
3. **Security Shortcuts**: Never skip input validation or authentication checks
4. **Performance Issues**: Always implement pagination for large datasets
5. **Poor Error Handling**: Provide meaningful error messages to users
```

### Handoff Checklist
```markdown
## Before Starting Development
- [ ] Review M&D brand guidelines and color specifications
- [ ] Understand B-BBEE compliance requirements thoroughly  
- [ ] Set up development environment with all required tools
- [ ] Obtain necessary API keys (Google Maps, AWS credentials)
- [ ] Review existing M&D infrastructure and integration points

## During Development
- [ ] Follow TDD approach with tests written first
- [ ] Implement features in the specified sequence
- [ ] Regular commits with descriptive messages
- [ ] Code reviews for all significant changes
- [ ] Continuous integration pipeline must pass

## Before Deployment
- [ ] All tests passing with required coverage
- [ ] Security scanning completed with no high/critical issues
- [ ] Performance testing meets SLA requirements
- [ ] Documentation complete and accessible
- [ ] Deployment runbook tested and validated
```

---

*This document provides complete technical constraints and standards for autonomous agent development of the LSCP platform. All requirements are mandatory unless explicitly marked as optional. Coding agents must adhere to these specifications to ensure successful deployment and integration with M&D's existing systems.*