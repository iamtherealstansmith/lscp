# M&D Local Sourcing & Compliance Platform (LSCP)
## Technical Specification & Implementation Guide

**Version:** 1.0  
**Date:** 26 August 2025  
**Prepared for:** Murray & Dickson Construction Group  
**Project Codename:** LSCP  
**Brand Colors:** Primary Blue `#004A96`, Secondary Orange `#F39500`  
**Philosophy:** *Khula Nathi* (Grow With Us)  

---

## Executive Summary

The **Local Sourcing & Compliance Platform (LSCP)** is a mobile-first, geolocation-driven procurement assistant designed specifically for Murray & Dickson Construction Group's national operations. This platform addresses critical operational pain points while advancing M&D's B-BBEE objectives and *Khula Nathi* community upliftment philosophy.

### Core Business Outcomes
- **Operational Efficiency**: Reduce material sourcing delays by 60%, cut logistics costs by 25%
- **Compliance Excellence**: Automate B-BBEE procurement tracking, achieve 90%+ document validity coverage
- **Community Impact**: Onboard 200+ local SMEs, increase local spend by 40% within 12 months
- **Strategic Advantage**: Enhanced tender competitiveness through demonstrated community engagement

---

## 1. Problem Statement & Opportunity

### Current Pain Points
**Operational Challenges:**
- Last-minute material shortages causing 15-20% project delays
- Long-haul transport increasing costs by 35% vs local sourcing
- Fragmented supplier information across personal networks and outdated spreadsheets
- Manual B-BBEE compliance tracking consuming 40+ hours per project monthly

**Strategic Gaps:**
- Under-utilized local SME ecosystem limiting preferential procurement
- Insufficient audit trails for B-BBEE verification
- Missed opportunities for community goodwill and tender scoring

### Market Opportunity
- **R2.8B annual procurement** across M&D's national operations
- **40+ active project sites** requiring coordinated supplier networks
- **Level 1 B-BBEE status** enabling preferential supplier development programs
- **Khula Nathi philosophy** creating authentic community partnership framework

---

## 2. Solution Architecture

### Platform Overview
LSCP is a Progressive Web Application (PWA) combining:
- **Geo-spatial supplier discovery** within configurable project site radius
- **Integrated compliance management** with automated B-BBEE tracking
- **Real-time procurement workflows** with approval routing
- **Analytics dashboard** for spend optimization and impact measurement

### Core Capabilities

#### 2.1 Geo-Sourcing Engine
- **Interactive Map Interface**: Google Maps integration with supplier location pins
- **Radius Configuration**: 5-100km search radius per project site
- **Category Filters**: Cement/concrete, steel/rebar, aggregates, timber, electrical, plumbing, PPE, equipment hire
- **Real-time Availability**: "Open now", delivery status, minimum stock thresholds

#### 2.2 Supplier Compliance Profiles
- **Structured Data Model**: Legal entity details, contact information, service categories
- **Document Management**: B-BBEE certificates, CSD registration, tax clearance, insurance
- **Automated Validation**: Expiry date tracking with 30/60/90-day renewal alerts
- **Performance Scoring**: Response time, delivery reliability, quality ratings

#### 2.3 Procurement Workflows
- **Quick RFQ System**: Multi-supplier quote requests with structured responses
- **Approval Routing**: Integration with M&D's existing approval hierarchies
- **Decision Documentation**: Reason codes for supplier selection (proximity, price, B-BBEE priority)
- **Order Tracking**: Delivery status, proof of delivery, quality feedback

#### 2.4 Analytics & Reporting
- **Operational Dashboards**: Spend by category/site/region, response times, delivery success rates
- **Compliance Metrics**: B-BBEE spend classification, local sourcing percentages, document coverage
- **Impact Measurement**: SME onboarding, payment term improvements, community job creation

---

## 3. Technical Requirements

### 3.1 Platform Architecture
```
Frontend: Progressive Web App (PWA)
- React.js 18+ with TypeScript
- Responsive design (mobile-first)
- Offline capability with service workers
- Google Maps JavaScript API integration

Backend: Microservices Architecture
- Node.js with Express.js framework
- PostgreSQL primary database
- Redis for caching and geospatial queries
- AWS S3 for document storage

APIs & Integrations:
- RIB BuildSmart ERP integration (existing M&D system)
- Google Maps Platform (Places, Geocoding, Distance Matrix)
- Government registry APIs (CSD, CIDB where available)
- WhatsApp Business API for supplier communication
```

### 3.2 Security & Compliance Framework
- **Authentication**: OAuth 2.0 with M&D Active Directory integration
- **Authorization**: Role-based access control (RBAC)
- **Data Protection**: POPIA-compliant data handling and retention
- **Audit Trail**: Immutable activity logs for all transactions
- **Encryption**: TLS 1.3 in transit, AES-256 at rest

### 3.3 Performance Requirements
- **Response Time**: < 2 seconds for map-based searches
- **Availability**: 99.5% uptime during business hours
- **Scalability**: Support 500+ concurrent users across 50+ project sites
- **Offline Capability**: Core supplier data cached for 48-hour offline access

---

## 4. Data Models & API Specifications

### 4.1 Core Entities

#### Supplier Profile
```json
{
  "supplierId": "uuid",
  "legalName": "string",
  "tradingName": "string",
  "registrationNumber": "string",
  "vatNumber": "string",
  "coordinates": {
    "latitude": "decimal",
    "longitude": "decimal"
  },
  "contactDetails": {
    "phone": "string",
    "email": "string",
    "whatsapp": "string"
  },
  "complianceProfile": {
    "bbbeeLevel": "1-8",
    "blackOwnership": "percentage",
    "blackWomenOwnership": "percentage",
    "csdNumber": "string",
    "taxClearance": {
      "status": "valid|expired|pending",
      "expiryDate": "date"
    }
  },
  "serviceCategories": ["array"],
  "deliveryCapability": {
    "radius": "integer",
    "fleetSize": "integer",
    "minimumOrder": "decimal"
  },
  "performanceMetrics": {
    "responseTime": "decimal",
    "deliveryReliability": "percentage",
    "qualityRating": "1-5"
  }
}
```

#### RFQ (Request for Quotation)
```json
{
  "rfqId": "uuid",
  "projectSite": {
    "siteId": "string",
    "siteName": "string",
    "coordinates": "object"
  },
  "requestedBy": {
    "userId": "uuid",
    "name": "string",
    "role": "string"
  },
  "items": [
    {
      "description": "string",
      "quantity": "decimal",
      "unit": "string",
      "specifications": "text"
    }
  ],
  "deliveryRequirement": {
    "type": "pickup|delivery",
    "preferredDate": "date",
    "window": "morning|afternoon|flexible"
  },
  "suppliers": ["array of supplier IDs"],
  "responses": [
    {
      "supplierId": "uuid",
      "quotedAmount": "decimal",
      "leadTime": "integer",
      "notes": "text",
      "attachments": ["array"]
    }
  ],
  "decision": {
    "selectedSupplier": "uuid",
    "reasonCode": "proximity|price|bbbee|quality|relationship",
    "approvedBy": "uuid",
    "approvalDate": "date"
  }
}
```

### 4.2 API Endpoints

#### Supplier Management
```
GET /api/v1/suppliers/search
Parameters: lat, lng, radius, categories[], availability
Response: Paginated supplier list with distance calculation

POST /api/v1/suppliers
Body: Supplier profile data
Response: Created supplier with generated ID

PUT /api/v1/suppliers/{id}/compliance
Body: Updated compliance documents
Response: Validation status and expiry alerts
```

#### RFQ Workflows
```
POST /api/v1/rfq
Body: RFQ details with item specifications
Response: Created RFQ with notification triggers

GET /api/v1/rfq/{id}/responses
Response: Supplier quotations with comparison matrix

PUT /api/v1/rfq/{id}/decision
Body: Supplier selection with approval workflow
Response: Purchase request routing status
```

#### Analytics & Reporting
```
GET /api/v1/analytics/spend
Parameters: dateRange, siteId, category
Response: Spend breakdown with B-BBEE classification

GET /api/v1/analytics/performance
Parameters: supplierId, timeframe
Response: Supplier performance metrics and trends

GET /api/v1/reports/compliance
Parameters: reportType, format
Response: Exportable compliance reports (PDF/Excel)
```

---

## 5. User Experience Design

### 5.1 Design System
**Color Palette:**
- Primary Blue: `#004A96` (headers, CTAs, active states)
- Secondary Orange: `#F39500` (highlights, success states, warnings)
- Supporting Colors: `#FFFFFF` (backgrounds), `#333333` (text), `#F5F5F5` (cards)

**Typography:**
- Headings: Roboto Bold
- Body Text: Roboto Regular
- Data/Numbers: Roboto Mono

**Iconography:**
- Material Design Icons for consistency
- Custom M&D logo integration
- Supplier category icons (hammer, truck, hard hat, etc.)

### 5.2 Key User Flows

#### Site Team Quick Sourcing Flow
1. **Location Input**: Auto-detect or manual entry of project site coordinates
2. **Category Selection**: Quick filters for material/service type needed
3. **Supplier Discovery**: Map view with nearby suppliers, distance, and availability
4. **Contact & RFQ**: One-tap WhatsApp, phone, or structured quote request
5. **Comparison & Selection**: Side-by-side quotes with B-BBEE scoring prominence
6. **Approval & Tracking**: Submit for approval, track delivery status

#### Procurement Officer Management Flow
1. **Dashboard Overview**: Pending RFQs, compliance alerts, spend summaries
2. **Supplier Vetting**: Review applications, validate documents, approve profiles
3. **Policy Configuration**: Set B-BBEE preferences, approval thresholds, compliance rules
4. **Reporting**: Generate compliance reports, spend analysis, supplier performance

#### Supplier Onboarding Flow
1. **Registration Wizard**: Guided profile creation with document upload
2. **Compliance Verification**: Automated checks with manual review queue
3. **Service Area Mapping**: Define delivery zones and service capabilities
4. **Profile Activation**: Approval workflow with welcome communications
5. **Performance Tracking**: Ongoing rating system and improvement recommendations

---

## 6. Integration Requirements

### 6.1 RIB BuildSmart ERP Integration
**Objectives:**
- Sync supplier master data bidirectionally
- Route approved purchase requests to existing procurement workflows
- Import project site coordinates and budget allocations
- Export spend data for financial reporting

**Technical Approach:**
- RESTful API integration with BuildSmart's existing endpoints
- Daily batch synchronization for master data
- Real-time API calls for purchase request routing
- Webhook notifications for status updates

**Data Mapping:**
```
LSCP Supplier → BuildSmart Vendor Master
LSCP RFQ → BuildSmart Purchase Requisition  
LSCP Project Site → BuildSmart Project/Contract
LSCP Spend Analytics → BuildSmart Cost Centers
```

### 6.2 External Service Integrations

#### Google Maps Platform
- **Places API**: Supplier location discovery and validation
- **Geocoding API**: Address standardization and coordinate conversion
- **Distance Matrix API**: Real-time travel time and distance calculations
- **Maps JavaScript API**: Interactive map interface with custom markers

#### Government Registry APIs
- **CSD (Central Supplier Database)**: Automated supplier verification where available
- **CIDB**: Construction industry registration validation
- **SARS eFiling**: Tax clearance status verification (supplier-consented)

#### Communication Channels
- **WhatsApp Business API**: Instant supplier communication
- **Email Services**: Automated notifications and document delivery
- **SMS Gateway**: Critical alerts and two-factor authentication

---

## 7. Security & Compliance Framework

### 7.1 POPIA Compliance
**Data Minimization:**
- Collect only essential business information
- Automated data retention policies with archival schedules
- Granular consent management for supplier data sharing

**Access Controls:**
- Role-based permissions aligned with job functions
- Multi-factor authentication for sensitive operations
- Session management with automatic timeout

**Audit & Transparency:**
- Complete activity logging for all data access
- Supplier portal for consent management and data visibility
- Regular compliance assessments and policy updates

### 7.2 Business Continuity
**Backup & Recovery:**
- Daily automated backups with 30-day retention
- Cross-region replication for disaster recovery
- RTO: 4 hours, RPO: 1 hour for critical data

**Monitoring & Alerting:**
- 24/7 system monitoring with escalation procedures
- Performance metrics tracking with SLA alerts
- Security incident response procedures

---

## 8. Implementation Roadmap

### Phase 1: MVP Foundation (Weeks 1-8)
**Scope:** Core geo-sourcing and supplier management
- User authentication and role management
- Interactive map with supplier discovery
- Basic supplier profiles and document storage
- Simple RFQ workflow with email notifications
- Mobile-responsive PWA deployment

**Success Criteria:**
- 3 pilot project sites operational
- 50 suppliers onboarded and verified
- 100+ successful RFQ transactions
- < 3 second map search response time

### Phase 2: Integration & Analytics (Weeks 9-16)
**Scope:** ERP integration and advanced reporting
- RIB BuildSmart bidirectional sync
- Compliance dashboard with B-BBEE tracking
- Performance analytics and spend reporting
- WhatsApp integration for instant communication
- Advanced approval workflows

**Success Criteria:**
- Seamless ERP data flow established
- Automated compliance reporting functional
- 10+ project sites using integrated workflows
- 90%+ supplier document validity maintained

### Phase 3: Optimization & Scale (Weeks 17-24)
**Scope:** Advanced features and national rollout
- Predictive analytics for demand forecasting
- Supplier development programs integration
- Mobile app optimization with offline capability
- Advanced search and filtering capabilities
- Full national deployment

**Success Criteria:**
- 25+ project sites operational
- 200+ verified suppliers in database
- 40% increase in local sourcing documented
- Platform supporting 500+ concurrent users

---

## 9. Success Metrics & KPIs

### 9.1 Operational Excellence
- **Sourcing Efficiency**: Reduce average sourcing time from 4 hours to 30 minutes
- **Delivery Performance**: Achieve 95% on-time delivery rate
- **Cost Optimization**: Realize 25% logistics cost reduction vs traditional methods
- **Response Quality**: Maintain 90%+ RFQ response rate within 24 hours

### 9.2 Compliance & Community Impact
- **B-BBEE Performance**: Increase preferential procurement to 80% of eligible spend
- **Document Compliance**: Maintain 95% valid document coverage across supplier base
- **Local Sourcing**: Achieve 60% of spend within 50km of project sites
- **SME Development**: Onboard 200+ local SMEs with active transaction history

### 9.3 Platform Adoption
- **User Engagement**: 80% monthly active user rate among project teams
- **Transaction Volume**: Process 1,000+ RFQs monthly across platform
- **Supplier Satisfaction**: Maintain 4.5/5 average supplier rating
- **System Reliability**: Achieve 99.5% uptime during business hours

---

## 10. Risk Management & Mitigation

### 10.1 Technical Risks
**Risk:** Third-party API dependencies (Google Maps, government registries)
**Mitigation:** Implement fallback services, cached data, and graceful degradation

**Risk:** ERP integration complexity with RIB BuildSmart
**Mitigation:** Phased integration approach with comprehensive testing and rollback procedures

**Risk:** Performance degradation with large supplier datasets
**Mitigation:** Database optimization, caching strategies, and CDN implementation

### 10.2 Business Risks
**Risk:** Supplier adoption challenges, especially SMEs with limited digital literacy
**Mitigation:** Comprehensive onboarding support, training programs, and telephone assistance

**Risk:** Resistance to workflow changes from existing procurement teams
**Mitigation:** Change management program with champions, training, and gradual rollout

**Risk:** Compliance requirement changes (B-BBEE regulations, POPIA updates)
**Mitigation:** Modular compliance engine with configurable rules and automated updates

---

## 11. Deployment & Operations

### 11.1 Infrastructure Requirements
**Cloud Platform:** AWS (aligned with M&D's existing infrastructure)
- **Compute:** ECS Fargate for containerized microservices
- **Database:** RDS PostgreSQL with read replicas
- **Storage:** S3 for documents, CloudFront for global distribution
- **Monitoring:** CloudWatch with custom dashboards

**Development Pipeline:**
- **Source Control:** Git with feature branch workflow
- **CI/CD:** GitHub Actions with automated testing and deployment
- **Testing:** Unit tests (90% coverage), integration tests, end-to-end testing
- **Security:** Automated vulnerability scanning, dependency updates

### 11.2 Support & Maintenance
**Training Program:**
- Role-specific training materials and video tutorials
- Train-the-trainer sessions for site supervisors
- Ongoing support documentation and knowledge base

**Support Structure:**
- **Tier 1:** Help desk for basic user support (8am-5pm)
- **Tier 2:** Technical support for system issues (24/7)
- **Tier 3:** Development team for complex technical problems

**Maintenance Schedule:**
- **Daily:** Automated backups and health checks
- **Weekly:** Performance optimization and security updates  
- **Monthly:** Feature releases and user feedback integration
- **Quarterly:** Comprehensive system reviews and planning

---

## 12. Conclusion & Next Steps

The LSCP platform represents a strategic investment in M&D's operational efficiency, compliance excellence, and community impact objectives. By combining practical procurement tools with embedded B-BBEE workflows, the platform creates measurable value across multiple business dimensions while advancing the *Khula Nathi* philosophy of growing together with local communities.

### Immediate Actions Required:
1. **Stakeholder Alignment:** Confirm scope and success criteria with procurement, finance, and operations teams
2. **Pilot Site Selection:** Identify 3-5 representative project sites for initial deployment
3. **Technical Architecture Review:** Validate integration approach with IT and RIB BuildSmart teams
4. **Supplier Outreach:** Begin preliminary discussions with key supplier communities

### Success Factors:
- **Executive Sponsorship:** Strong leadership support for change management
- **User-Centric Design:** Continuous feedback integration from site teams
- **Data Quality:** Comprehensive supplier vetting and document management
- **Community Partnership:** Authentic engagement with local supplier ecosystems

**The LSCP platform will transform M&D's procurement approach from reactive sourcing to strategic community partnership, creating lasting competitive advantages while delivering immediate operational benefits.**

---

*This specification serves as the comprehensive blueprint for LSCP development, providing coding agents with complete technical requirements, business context, and implementation guidance necessary for autonomous development execution.*