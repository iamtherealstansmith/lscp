# LSCP API Specifications & Data Models
## Complete Technical Reference for Agent Development

**Project:** M&D Local Sourcing & Compliance Platform (LSCP)  
**Version:** 1.0  
**Date:** 26 August 2025  
**API Version:** v1  
**Base URL:** `https://api.lscp.mdconstruction.co.za/v1`

---

## API Authentication

### Authentication Method
```http
POST /auth/login
Content-Type: application/json

{
  "email": "user@mdconstruction.co.za",
  "password": "SecurePassword123",
  "rememberMe": false
}

Response:
{
  "success": true,
  "data": {
    "accessToken": "jwt-token-here",
    "refreshToken": "refresh-token-here",
    "user": {
      "id": "uuid",
      "email": "user@mdconstruction.co.za",
      "name": "John Doe",
      "role": "SITE_SUPERVISOR",
      "permissions": ["CREATE_RFQ", "APPROVE_SMALL_ORDERS"]
    },
    "expiresIn": 28800
  }
}
```

### Authorization Header
```http
Authorization: Bearer {jwt-token}
```

---

## Core Data Models

### User Model
```typescript
interface User {
  id: string;                    // UUID primary key
  email: string;                 // Unique, validated email
  name: string;                  // Full display name
  phone?: string;                // Optional phone number
  role: UserRole;                // Enum: SITE_TEAM | SITE_SUPERVISOR | PROCUREMENT_OFFICER | PROJECT_MANAGER | ADMIN
  permissions: Permission[];      // Array of specific permissions
  projectSites: string[];        // Array of assigned project site IDs
  isActive: boolean;             // Account status
  lastLoginAt?: Date;            // Last successful login
  createdAt: Date;               // Account creation timestamp
  updatedAt: Date;               // Last modification timestamp
  createdBy: string;             // UUID of creating user
  updatedBy: string;             // UUID of last updating user
}

enum UserRole {
  SITE_TEAM = "SITE_TEAM",
  SITE_SUPERVISOR = "SITE_SUPERVISOR", 
  PROCUREMENT_OFFICER = "PROCUREMENT_OFFICER",
  PROJECT_MANAGER = "PROJECT_MANAGER",
  ADMIN = "ADMIN"
}

enum Permission {
  VIEW_SUPPLIERS = "VIEW_SUPPLIERS",
  CREATE_RFQ = "CREATE_RFQ",
  APPROVE_SMALL_ORDERS = "APPROVE_SMALL_ORDERS",    // Up to R50,000
  APPROVE_LARGE_ORDERS = "APPROVE_LARGE_ORDERS",    // Above R50,000
  MANAGE_SUPPLIERS = "MANAGE_SUPPLIERS",
  VIEW_ANALYTICS = "VIEW_ANALYTICS",
  MANAGE_USERS = "MANAGE_USERS",
  SYSTEM_CONFIG = "SYSTEM_CONFIG"
}
```

### Supplier Model
```typescript
interface Supplier {
  id: string;                    // UUID primary key
  legalName: string;             // Official registered business name
  tradingName?: string;          // Trading/brand name if different
  registrationNumber: string;     // Company registration number
  vatNumber: string;             // VAT registration number
  
  // Contact Information
  contactDetails: {
    primaryContact: {
      name: string;
      phone: string;
      email: string;
      whatsapp?: string;
      position: string;
    };
    alternativeContacts: ContactPerson[];
    physicalAddress: Address;
    postalAddress?: Address;
  };
  
  // Geographic Data
  coordinates: {
    latitude: number;            // Geographic latitude (WGS84)
    longitude: number;           // Geographic longitude (WGS84)
    accuracy?: number;           // Accuracy in meters
  };
  
  // Service Capabilities
  serviceProfile: {
    categories: ServiceCategory[];  // Array of service categories
    deliveryCapability: {
      maxRadius: number;         // Delivery radius in kilometers
      fleetSize?: number;        // Number of delivery vehicles
      deliveryDays: string[];    // Available delivery days
      minimumOrder?: number;     // Minimum order value for delivery
      deliveryFee?: number;      // Standard delivery fee
    };
    operatingHours: {
      [day: string]: {           // Monday, Tuesday, etc.
        open: string;            // Opening time (HH:MM format)
        close: string;           // Closing time (HH:MM format)
        closed?: boolean;        // If closed on this day
      };
    };
  };
  
  // Compliance Information
  complianceProfile: {
    bbbeeLevel: BBBEELevel;      // B-BBEE level (1-8, EME, QSE)
    blackOwnership: number;      // Percentage black ownership
    blackWomenOwnership: number; // Percentage black women ownership
    youthOwnership: number;      // Percentage youth ownership
    documents: ComplianceDocument[];
  };
  
  // Performance Metrics
  performanceMetrics: {
    rating: number;              // Average rating (1-5)
    responseTime: number;        // Average response time in hours
    deliveryReliability: number; // Percentage on-time deliveries
    qualityRating: number;       // Quality score (1-5)
    totalOrders: number;         // Lifetime order count
    activeOrderCount: number;    // Current active orders
    lastOrderDate?: Date;        // Most recent order date
  };
  
  // System Fields
  status: SupplierStatus;        // PENDING | ACTIVE | SUSPENDED | INACTIVE
  onboardedBy: string;          // UUID of onboarding user
  verifiedBy?: string;          // UUID of verifying user
  verifiedAt?: Date;            // Verification timestamp
  isActive: boolean;
  createdAt: Date;
  updatedAt: Date;
  createdBy: string;
  updatedBy: string;
}

enum ServiceCategory {
  CEMENT_CONCRETE = "CEMENT_CONCRETE",
  STEEL_REBAR = "STEEL_REBAR",
  AGGREGATES = "AGGREGATES", 
  TIMBER_FORMWORK = "TIMBER_FORMWORK",
  BRICKS_BLOCKS = "BRICKS_BLOCKS",
  WATERPROOFING = "WATERPROOFING",
  ELECTRICAL_SUPPLIES = "ELECTRICAL_SUPPLIES",
  PLUMBING_SUPPLIES = "PLUMBING_SUPPLIES",
  PPE_SAFETY = "PPE_SAFETY",
  TOOLS_EQUIPMENT = "TOOLS_EQUIPMENT",
  EQUIPMENT_HIRE = "EQUIPMENT_HIRE",
  TRANSPORT_LOGISTICS = "TRANSPORT_LOGISTICS",
  WASTE_MANAGEMENT = "WASTE_MANAGEMENT",
  SPECIALIZED_SERVICES = "SPECIALIZED_SERVICES"
}

enum BBBEELevel {
  LEVEL_1 = "LEVEL_1",
  LEVEL_2 = "LEVEL_2", 
  LEVEL_3 = "LEVEL_3",
  LEVEL_4 = "LEVEL_4",
  LEVEL_5 = "LEVEL_5",
  LEVEL_6 = "LEVEL_6",
  LEVEL_7 = "LEVEL_7",
  LEVEL_8 = "LEVEL_8",
  EME = "EME",                  // Exempt Micro Enterprise
  QSE = "QSE",                  // Qualifying Small Enterprise
  GENERIC = "GENERIC"           // Non-compliant
}

interface ComplianceDocument {
  id: string;
  type: DocumentType;
  fileName: string;
  fileUrl: string;
  uploadDate: Date;
  expiryDate?: Date;
  isValid: boolean;
  verifiedBy?: string;
  verifiedAt?: Date;
  notes?: string;
}

enum DocumentType {
  BBBEE_CERTIFICATE = "BBBEE_CERTIFICATE",
  TAX_CLEARANCE = "TAX_CLEARANCE",
  CSD_REGISTRATION = "CSD_REGISTRATION",
  CIDB_CERTIFICATE = "CIDB_CERTIFICATE",
  COID_CERTIFICATE = "COID_CERTIFICATE",
  PUBLIC_LIABILITY = "PUBLIC_LIABILITY",
  PROFESSIONAL_INDEMNITY = "PROFESSIONAL_INDEMNITY",
  BANKING_DETAILS = "BANKING_DETAILS",
  COMPANY_PROFILE = "COMPANY_PROFILE"
}
```

### RFQ (Request for Quotation) Model
```typescript
interface RFQ {
  id: string;                    // UUID primary key
  rfqNumber: string;             // Human-readable RFQ number (e.g., RFQ-2025-001234)
  
  // Project Information
  projectSite: {
    id: string;                  // Project site ID
    name: string;                // Project name
    address: string;             // Site address
    coordinates: {
      latitude: number;
      longitude: number;
    };
    contactPerson: string;       // On-site contact name
    contactPhone: string;        // On-site contact phone
  };
  
  // Request Details
  requestDetails: {
    title: string;               // Brief RFQ title
    description?: string;        // Detailed description
    urgencyLevel: UrgencyLevel;  // LOW | MEDIUM | HIGH | EMERGENCY
    category: ServiceCategory;   // Primary category for this RFQ
    deliveryType: DeliveryType;  // PICKUP | DELIVERY | FLEXIBLE
    preferredDate: Date;         // When materials are needed
    deliveryWindow?: string;     // Time window (e.g., "08:00-12:00")
  };
  
  // Items Requested
  items: RFQItem[];
  
  // Supplier Selection
  targetSuppliers: string[];     // Array of supplier IDs to send RFQ to
  invitedSuppliers: string[];    // Suppliers who received the RFQ
  respondedSuppliers: string[];  // Suppliers who provided quotes
  
  // Quotes and Selection
  quotes: SupplierQuote[];
  selectedQuote?: string;        // ID of selected quote
  selectionReason?: string;      // Reason for supplier selection
  
  // Approval Workflow
  approvalWorkflow: {
    requiredApprovers: string[]; // User IDs who must approve
    approvals: Approval[];       // Approval history
    currentStatus: ApprovalStatus;
    totalValue: number;          // Total RFQ value for approval routing
  };
  
  // System Fields
  status: RFQStatus;
  requestedBy: string;          // User ID of requestor
  createdAt: Date;
  updatedAt: Date;
  closedAt?: Date;              // When RFQ was closed/completed
}

interface RFQItem {
  id: string;
  description: string;          // Item description
  specifications?: string;      // Technical specifications
  quantity: number;            // Quantity requested
  unit: string;                // Unit of measure (kg, m³, pieces, etc.)
  estimatedUnitPrice?: number; // Optional price estimate
  notes?: string;              // Additional notes for this item
}

interface SupplierQuote {
  id: string;
  supplierId: string;
  items: QuoteItem[];
  totalAmount: number;
  validUntil: Date;            // Quote expiry date
  deliveryDate: Date;          // Proposed delivery date
  deliveryFee?: number;        // Delivery charges
  paymentTerms: string;        // Payment terms offered
  notes?: string;              // Additional notes from supplier
  attachments: string[];       // URLs to attached documents
  submittedAt: Date;
  respondedBy: string;         // Supplier contact who responded
}

interface QuoteItem {
  rfqItemId: string;           // Reference to RFQ item
  unitPrice: number;
  totalPrice: number;
  alternativeDescription?: string; // If supplier suggests alternative
  leadTime?: number;           // Item-specific lead time in days
  notes?: string;
}

enum UrgencyLevel {
  LOW = "LOW",                 // Standard procurement (7+ days)
  MEDIUM = "MEDIUM",           // Expedited (3-7 days)
  HIGH = "HIGH",               // Urgent (1-3 days)
  EMERGENCY = "EMERGENCY"      // Same day required
}

enum DeliveryType {
  PICKUP = "PICKUP",           // Buyer will collect
  DELIVERY = "DELIVERY",       // Supplier must deliver
  FLEXIBLE = "FLEXIBLE"        // Either option acceptable
}

enum RFQStatus {
  DRAFT = "DRAFT",             // Being created
  SENT = "SENT",               // Sent to suppliers
  QUOTES_RECEIVED = "QUOTES_RECEIVED", // At least one quote received
  EVALUATION = "EVALUATION",   // Quotes being evaluated
  APPROVED = "APPROVED",       // Selection approved
  ORDERED = "ORDERED",         // Purchase order created
  COMPLETED = "COMPLETED",     // Delivered and closed
  CANCELLED = "CANCELLED"      // Cancelled before completion
}
```

---

## API Endpoints

### Authentication Endpoints

#### Login
```http
POST /auth/login
Content-Type: application/json

Request Body:
{
  "email": "string",
  "password": "string", 
  "rememberMe": boolean
}

Response 200:
{
  "success": true,
  "data": {
    "accessToken": "string",
    "refreshToken": "string",
    "user": User,
    "expiresIn": number
  }
}

Response 401:
{
  "success": false,
  "error": {
    "code": "INVALID_CREDENTIALS",
    "message": "Invalid email or password"
  }
}
```

#### Refresh Token
```http
POST /auth/refresh
Content-Type: application/json

Request Body:
{
  "refreshToken": "string"
}

Response 200:
{
  "success": true,
  "data": {
    "accessToken": "string",
    "expiresIn": number
  }
}
```

### Supplier Management Endpoints

#### Search Suppliers by Location
```http
GET /suppliers/search
Query Parameters:
- lat: number (required) - Latitude of search center
- lng: number (required) - Longitude of search center  
- radius: number (default: 50) - Search radius in kilometers
- categories: string[] (optional) - Array of service categories
- bbbeeLevel: string[] (optional) - Array of B-BBEE levels
- availability: boolean (optional) - Filter by current availability
- limit: number (default: 50) - Maximum results to return
- offset: number (default: 0) - Pagination offset

Response 200:
{
  "success": true,
  "data": {
    "suppliers": [
      {
        "id": "string",
        "name": "string",
        "distance": number,
        "coordinates": {
          "latitude": number,
          "longitude": number
        },
        "categories": ServiceCategory[],
        "bbbeeLevel": BBBEELevel,
        "rating": number,
        "isAvailable": boolean,
        "contactDetails": {
          "phone": "string",
          "email": "string"
        }
      }
    ],
    "total": number,
    "hasMore": boolean
  }
}
```

#### Get Supplier Details
```http
GET /suppliers/:id

Response 200:
{
  "success": true,
  "data": Supplier
}

Response 404:
{
  "success": false,
  "error": {
    "code": "SUPPLIER_NOT_FOUND",
    "message": "Supplier not found"
  }
}
```

#### Create Supplier
```http
POST /suppliers
Content-Type: application/json
Authorization: Bearer {token}

Request Body: Omit id, system fields (createdAt, updatedAt, etc.)
{
  "legalName": "string",
  "tradingName": "string", 
  "registrationNumber": "string",
  "vatNumber": "string",
  "contactDetails": { ... },
  "coordinates": { ... },
  "serviceProfile": { ... },
  "complianceProfile": { ... }
}

Response 201:
{
  "success": true,
  "data": Supplier
}

Response 400:
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid supplier data",
    "details": {
      "field": "vatNumber",
      "message": "VAT number format is invalid"
    }
  }
}
```

#### Upload Supplier Document
```http
POST /suppliers/:id/documents
Content-Type: multipart/form-data
Authorization: Bearer {token}

Form Fields:
- file: File (required) - Document file (PDF, JPG, PNG)
- type: DocumentType (required) - Document type
- expiryDate: string (optional) - ISO date string for expiry

Response 201:
{
  "success": true,
  "data": {
    "document": ComplianceDocument,
    "uploadUrl": "string"
  }
}
```

### RFQ Management Endpoints

#### Create RFQ
```http
POST /rfq
Content-Type: application/json
Authorization: Bearer {token}

Request Body:
{
  "projectSite": {
    "id": "string",
    "name": "string", 
    "address": "string",
    "coordinates": { ... },
    "contactPerson": "string",
    "contactPhone": "string"
  },
  "requestDetails": {
    "title": "string",
    "description": "string",
    "urgencyLevel": UrgencyLevel,
    "category": ServiceCategory,
    "deliveryType": DeliveryType,
    "preferredDate": "string",
    "deliveryWindow": "string"
  },
  "items": RFQItem[],
  "targetSuppliers": "string[]"
}

Response 201:
{
  "success": true,
  "data": RFQ
}
```

#### Get RFQ Details
```http
GET /rfq/:id
Authorization: Bearer {token}

Response 200:
{
  "success": true,
  "data": RFQ
}
```

#### Submit Supplier Quote
```http
POST /rfq/:id/quotes
Content-Type: application/json
Authorization: Bearer {token}

Request Body:
{
  "items": QuoteItem[],
  "validUntil": "string",
  "deliveryDate": "string", 
  "deliveryFee": number,
  "paymentTerms": "string",
  "notes": "string"
}

Response 201:
{
  "success": true,
  "data": SupplierQuote
}
```

#### Select Quote
```http
PUT /rfq/:id/selection
Content-Type: application/json
Authorization: Bearer {token}

Request Body:
{
  "selectedQuoteId": "string",
  "selectionReason": "string"
}

Response 200:
{
  "success": true,
  "data": RFQ
}
```

### Analytics Endpoints

#### Get Procurement Dashboard
```http
GET /analytics/dashboard
Query Parameters:
- dateFrom: string (ISO date)
- dateTo: string (ISO date)
- projectSites: string[] (optional)
- categories: string[] (optional)

Authorization: Bearer {token}

Response 200:
{
  "success": true,
  "data": {
    "summary": {
      "totalSpend": number,
      "localSpend": number,
      "bbbeeSpend": number,
      "avgResponseTime": number,
      "onTimeDelivery": number
    },
    "spendByCategory": [
      {
        "category": ServiceCategory,
        "amount": number,
        "percentage": number
      }
    ],
    "spendByBBBEE": [
      {
        "level": BBBEELevel,
        "amount": number,
        "percentage": number
      }
    ],
    "topSuppliers": [
      {
        "supplierId": "string",
        "name": "string",
        "totalOrders": number,
        "totalValue": number,
        "rating": number
      }
    ],
    "recentActivity": [
      {
        "type": "RFQ_CREATED" | "QUOTE_RECEIVED" | "ORDER_COMPLETED",
        "description": "string",
        "timestamp": "string",
        "user": "string"
      }
    ]
  }
}
```

#### Generate Compliance Report
```http
POST /analytics/reports/compliance
Content-Type: application/json
Authorization: Bearer {token}

Request Body:
{
  "reportType": "MONTHLY" | "QUARTERLY" | "ANNUAL" | "CUSTOM",
  "dateFrom": "string",
  "dateTo": "string", 
  "projectSites": "string[]",
  "format": "PDF" | "EXCEL" | "JSON"
}

Response 200:
{
  "success": true,
  "data": {
    "reportId": "string",
    "downloadUrl": "string",
    "generatedAt": "string",
    "expiresAt": "string"
  }
}
```

---

## Error Handling

### Standard Error Response Format
```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human readable error message",
    "details": "Additional technical details",
    "timestamp": "2025-08-26T14:30:00Z",
    "requestId": "uuid-v4-request-id",
    "path": "/api/v1/suppliers"
  }
}
```

### Standard Error Codes
```typescript
enum ErrorCode {
  // Authentication & Authorization
  INVALID_CREDENTIALS = "INVALID_CREDENTIALS",
  TOKEN_EXPIRED = "TOKEN_EXPIRED", 
  INSUFFICIENT_PERMISSIONS = "INSUFFICIENT_PERMISSIONS",
  
  // Validation Errors
  VALIDATION_ERROR = "VALIDATION_ERROR",
  MISSING_REQUIRED_FIELD = "MISSING_REQUIRED_FIELD",
  INVALID_FORMAT = "INVALID_FORMAT",
  
  // Resource Errors  
  RESOURCE_NOT_FOUND = "RESOURCE_NOT_FOUND",
  RESOURCE_ALREADY_EXISTS = "RESOURCE_ALREADY_EXISTS",
  RESOURCE_CONFLICT = "RESOURCE_CONFLICT",
  
  // Business Logic Errors
  SUPPLIER_NOT_ACTIVE = "SUPPLIER_NOT_ACTIVE",
  RFQ_ALREADY_CLOSED = "RFQ_ALREADY_CLOSED", 
  QUOTE_EXPIRED = "QUOTE_EXPIRED",
  APPROVAL_REQUIRED = "APPROVAL_REQUIRED",
  
  // System Errors
  INTERNAL_SERVER_ERROR = "INTERNAL_SERVER_ERROR",
  DATABASE_ERROR = "DATABASE_ERROR",
  EXTERNAL_API_ERROR = "EXTERNAL_API_ERROR",
  RATE_LIMIT_EXCEEDED = "RATE_LIMIT_EXCEEDED"
}
```

---

## Rate Limiting

### Rate Limit Headers
```http
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 87  
X-RateLimit-Reset: 1693053600
X-RateLimit-Window: 60
```

### Rate Limits by Endpoint Type
```markdown
Authentication Endpoints: 5 requests per 15 minutes per IP
Search Endpoints: 100 requests per minute per user
CRUD Endpoints: 200 requests per minute per user
File Upload Endpoints: 10 requests per minute per user
Analytics Endpoints: 50 requests per minute per user
```

---

## Database Schema (PostgreSQL + PostGIS)

### Core Tables Structure
```sql
-- Users table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    phone VARCHAR(50),
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(50) NOT NULL CHECK (role IN ('SITE_TEAM', 'SITE_SUPERVISOR', 'PROCUREMENT_OFFICER', 'PROJECT_MANAGER', 'ADMIN')),
    permissions TEXT[] DEFAULT '{}',
    project_sites UUID[] DEFAULT '{}',
    is_active BOOLEAN DEFAULT true,
    last_login_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by UUID REFERENCES users(id),
    updated_by UUID REFERENCES users(id)
);

-- Suppliers table with spatial support
CREATE TABLE suppliers (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    legal_name VARCHAR(255) NOT NULL,
    trading_name VARCHAR(255),
    registration_number VARCHAR(100) UNIQUE NOT NULL,
    vat_number VARCHAR(50) UNIQUE NOT NULL,
    contact_details JSONB NOT NULL,
    coordinates GEOGRAPHY(POINT, 4326) NOT NULL,
    service_profile JSONB NOT NULL,
    compliance_profile JSONB NOT NULL,
    performance_metrics JSONB DEFAULT '{}',
    status VARCHAR(20) DEFAULT 'PENDING' CHECK (status IN ('PENDING', 'ACTIVE', 'SUSPENDED', 'INACTIVE')),
    onboarded_by UUID REFERENCES users(id),
    verified_by UUID REFERENCES users(id),
    verified_at TIMESTAMP,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by UUID REFERENCES users(id),
    updated_by UUID REFERENCES users(id)
);

-- Spatial index for fast geographic queries
CREATE INDEX idx_suppliers_location ON suppliers USING GIST(coordinates);
CREATE INDEX idx_suppliers_active ON suppliers(is_active, status);

-- RFQ table
CREATE TABLE rfq (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    rfq_number VARCHAR(50) UNIQUE NOT NULL,
    project_site JSONB NOT NULL,
    request_details JSONB NOT NULL,
    items JSONB NOT NULL,
    target_suppliers UUID[] DEFAULT '{}',
    invited_suppliers UUID[] DEFAULT '{}',
    responded_suppliers UUID[] DEFAULT '{}',
    selected_quote UUID,
    selection_reason TEXT,
    approval_workflow JSONB NOT NULL,
    status VARCHAR(20) DEFAULT 'DRAFT' CHECK (status IN ('DRAFT', 'SENT', 'QUOTES_RECEIVED', 'EVALUATION', 'APPROVED', 'ORDERED', 'COMPLETED', 'CANCELLED')),
    requested_by UUID REFERENCES users(id) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    closed_at TIMESTAMP
);

-- Supplier quotes table
CREATE TABLE supplier_quotes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    rfq_id UUID REFERENCES rfq(id) ON DELETE CASCADE,
    supplier_id UUID REFERENCES suppliers(id),
    items JSONB NOT NULL,
    total_amount DECIMAL(15,2) NOT NULL,
    valid_until TIMESTAMP NOT NULL,
    delivery_date TIMESTAMP NOT NULL,
    delivery_fee DECIMAL(10,2),
    payment_terms TEXT,
    notes TEXT,
    attachments TEXT[] DEFAULT '{}',
    submitted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    responded_by UUID REFERENCES users(id)
);

-- Document storage table
CREATE TABLE documents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    entity_type VARCHAR(20) NOT NULL CHECK (entity_type IN ('SUPPLIER', 'RFQ', 'QUOTE')),
    entity_id UUID NOT NULL,
    document_type VARCHAR(50) NOT NULL,
    file_name VARCHAR(255) NOT NULL,
    file_url VARCHAR(500) NOT NULL,
    file_size INTEGER,
    mime_type VARCHAR(100),
    upload_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expiry_date TIMESTAMP,
    is_valid BOOLEAN DEFAULT true,
    verified_by UUID REFERENCES users(id),
    verified_at TIMESTAMP,
    notes TEXT,
    created_by UUID REFERENCES users(id)
);

-- Performance and audit tables
CREATE TABLE audit_log (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    action VARCHAR(100) NOT NULL,
    entity_type VARCHAR(50) NOT NULL,
    entity_id UUID,
    changes JSONB,
    ip_address INET,
    user_agent TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes for performance
CREATE INDEX idx_rfq_project_site ON rfq USING GIN((project_site->>'id'));
CREATE INDEX idx_rfq_status_date ON rfq(status, created_at);
CREATE INDEX idx_quotes_rfq_supplier ON supplier_quotes(rfq_id, supplier_id);
CREATE INDEX idx_documents_entity ON documents(entity_type, entity_id);
CREATE INDEX idx_audit_user_date ON audit_log(user_id, created_at);
```

---

*This API specification provides complete technical details for coding agents to implement the LSCP platform with proper data models, endpoints, validation rules, and database schema. All specifications include security considerations, performance requirements, and integration points necessary for successful implementation.*