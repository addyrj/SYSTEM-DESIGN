Cashify Pro - System Design Documentation
Authentication Service
Responsibilities
User Registration & Login (Customer, Agent, Technician, Admin)

JWT Token Issuance & Refresh

Multi-factor Authentication (Admin/Technician)

OAuth2 Integration (Google, Apple, Facebook)

Session Management

Password Reset & Recovery

Device-based Authentication (for mobile apps)

Owns
Authentication logic and validation

Token lifecycle management (JWT/Refresh tokens)

OAuth provider configurations

Password policies and encryption

Failed login attempt tracking

Blacklisted tokens

User Management Service
Responsibilities
User Profile Management (CRUD operations)

Role Assignment & Permissions (RBAC + ABAC)

Contact Information Management

User Preferences & Settings

User Deactivation/Archiving

Bulk User Operations (for corporate accounts)

Owns
User profiles

Roles (Customer, Pickup Agent, Warehouse Staff, Diagnostic Technician, Repair Technician, QC Inspector, Inventory Manager, Admin, Super Admin)

Permissions matrix

User activity history

Profile verification data (KYC documents)

Quote & Pricing Service
Responsibilities
Real-time Device Valuation

Price Calculation based on multiple factors

Quote Generation & Validity Management

Competitive Price Analysis

Market Price Intelligence

Quote History & Analytics

Bulk Quote Generation (for corporate sellers)

Owns
Pricing algorithms and rules

Device valuation models

Competitor price data

Historical quote data

Quote templates and terms

Order Management Service
Responsibilities
Sell Order Creation & Management

Order Status Tracking (from quote to pickup)

Order Cancellation & Modifications

Order History & Analytics

Bulk Order Processing

Order Document Generation (receipts, invoices)

Owns
Order lifecycle

Order status transitions

Order documents

Customer order history

Payment tracking (initial integration)

Pickup & Logistics Service
Responsibilities
Pickup Scheduling & Optimization

Agent Assignment & Management

Route Optimization (using Maps API)

Real-time Tracking (GPS integration)

Pickup Window Management

Cancellation & Rescheduling

Agent Performance Tracking

Owns
Agent profiles and availability

Pickup schedules and slots

Route data and optimization

Tracking information

Performance metrics for agents

Warehouse & Intake Service
Responsibilities
Multi-Warehouse Management

Device Intake Processing

QR Code Generation & Scanning

Initial Inspection & Documentation

Device Tagging & Storage Assignment

Warehouse Capacity Management

Inventory Transfer Between Warehouses

Owns
Warehouse configurations

Intake records

Device location tracking within warehouse

Storage bin management

Warehouse staff assignments

Diagnostic & Grading Service
Responsibilities
Automated Device Testing

Manual Inspection Workflows

Comprehensive Diagnostic Reports

Device Grading (A, B, C, D, F)

Defect Detection & Classification

Repair Recommendation Engine

Component Health Scoring

Owns
Diagnostic test suites

Grading algorithms

Defect classification system

Device test history

Component health databases

Repair Management Service
Responsibilities
Repair Job Creation & Assignment

Technician Skill Matching

Parts Requirement Calculation

Repair Status Tracking

Repair Cost Estimation

Repair Time Optimization

Technician Performance Monitoring

Owns
Repair job lifecycle

Technician assignments

Repair procedures database

Time tracking for repairs

Repair cost calculations

Parts Inventory Service
Responsibilities
Spare Parts Catalog Management

Parts Compatibility Database

Stock Level Monitoring

Reorder Point Calculation

Supplier Management

Parts Cost Tracking

Parts Usage Analytics

Owns
Parts inventory database

Supplier information

Parts compatibility matrix

Stock movement history

Parts pricing and cost data

Quality Control Service
Responsibilities
QC Checklist Management

Automated QC Testing

Manual Inspection Coordination

Certification Generation

Rework Management

QC Standards & Compliance

Quality Metrics Reporting

Owns
QC checklists and standards

QC test results

Certification documents

Rework tracking

Quality scorecards

Refurbished Inventory Service
Responsibilities
Refurbished Device Inventory Management

Inventory Status Tracking (Available, Reserved, Sold, Returned)

Multi-Channel Listing Management

Inventory Aging Analysis

Warranty Assignment

Serial Number Management

Inventory Valuation

Owns
Refurbished device inventory

Inventory status transitions

Warranty assignments

Channel listing mappings

Inventory valuation data

Pricing Engine Service
Responsibilities
Dynamic Pricing Calculations

Market Demand Analysis

Competitor Price Monitoring

Profit Margin Optimization

Promotional Pricing

Seasonal Price Adjustments

Price Elasticity Modeling

Owns
Pricing algorithms

Market data feeds

Competitor price database

Pricing rules and exceptions

Historical price data

Channel Integration Service
Responsibilities
Multi-Platform Listings (Website, Amazon, Flipkart, Offline)

Inventory Synchronization

Order Import/Export

Channel-specific Price Management

Commission Calculation

Sales Performance Analysis per Channel

Owns
Channel configurations

API keys and credentials

Listing templates

Commission structures

Channel performance metrics

Shipping & Fulfillment Service
Responsibilities
Order Fulfillment Processing

Courier Integration & Label Generation

Shipping Cost Calculation

Delivery Tracking

Returns & Exchange Management

International Shipping Compliance

Packaging Management

Owns
Shipping configurations

Courier partnerships

Shipping labels and documents

Tracking information

Return authorization data

Warranty & Support Service
Responsibilities
Warranty Policy Management

Warranty Activation & Tracking

Claim Processing & Validation

Repair/Replacement Authorization

Extended Warranty Sales

Support Ticket Management

Customer Service Analytics

Owns
Warranty policies

Warranty registrations

Claim history

Support tickets

Customer satisfaction data

Notification Service
Responsibilities
Multi-channel Notifications (Email, SMS, Push, In-App)

Notification Template Management

Delivery Status Tracking

Retry Logic for Failed Notifications

Notification Preference Management

Bulk Notification Processing

Analytics on Engagement

Owns
Notification templates

Delivery logs

User notification preferences

Channel configurations (SMTP, SMS gateways, etc.)

Analytics & Reporting Service
Responsibilities
Business Intelligence & Dashboards

Real-time Metrics Monitoring

Predictive Analytics

Custom Report Generation

Data Export Capabilities

Performance Benchmarking

Market Trend Analysis

Owns
Data aggregation models

Report templates

Dashboard configurations

Analytics algorithms

Historical data warehouse

API Gateway - Cashify Pro
Common Request Standards
Base URLs
Production: https://api.cashifypro.com/v1

Staging: https://staging-api.cashifypro.com/v1

Development: https://dev-api.cashifypro.com/v1

Headers
text
Authorization: Bearer <JWT_TOKEN>
Content-Type: application/json
X-Request-ID: <unique-request-uuid>
X-Client-ID: <web/mobile/partner>
X-Client-Version: <version-number>
Idempotency-Key: <uuid> (Required for POST/PUT/PATCH)
Accept-Language: en-US
Authentication APIs
POST /v1/auth/login
Authenticate users and returns JWT tokens with user role information

Request:

json
{
    "email": "user@example.com",
    "password": "password123",
    "device_id": "mobile-device-uuid",
    "device_type": "ios/android/web"
}
Response:

json
{
    "data": {
        "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9...",
        "refresh_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9...",
        "expires_in": 3600,
        "token_type": "Bearer",
        "user": {
            "id": "user-123",
            "email": "user@example.com",
            "name": "John Doe",
            "role": "customer",
            "permissions": ["device:sell", "order:view"]
        }
    }
}
POST /v1/auth/register
Register a new user (customer, agent, technician based on registration type)

Request:

json
{
    "registration_type": "customer",
    "email": "user@example.com",
    "password": "SecurePass123!",
    "name": "John Doe",
    "phone": "+911234567890",
    "city": "Delhi",
    "terms_accepted": true
}
POST /v1/auth/refresh
Refresh access token using refresh token

POST /v1/auth/logout
Invalidate current session

POST /v1/auth/password/reset
Initiate password reset

POST /v1/auth/verify/{token}
Verify email or phone

Quote & Valuation APIs
POST /v1/quotes/generate
Generate instant quote for a device

Request:

json
{
    "device_type": "smartphone",
    "brand": "Apple",
    "model": "iPhone 14 Pro",
    "storage": "256GB",
    "condition": {
        "body_condition": "good",
        "screen_condition": "excellent",
        "functional_issues": ["battery_drain"],
        "accessories_included": ["charger", "box"]
    },
    "imei": "123456789012345"
}
Response:

json
{
    "data": {
        "quote_id": "QT-20240104-001",
        "device_value": 45000,
        "deductions": 5000,
        "final_price": 40000,
        "valid_until": "2024-01-11T10:30:00Z",
        "breakdown": {
            "base_price": 50000,
            "condition_adjustment": -5000,
            "market_demand_bonus": 0,
            "promotional_bonus": 0
        }
    }
}
GET /v1/quotes/{quoteId}
Retrieve quote details

POST /v1/quotes/{quoteId}/accept
Accept a quote and create order

Order Management APIs
POST /v1/orders
Create a new sell order

Request:

json
{
    "quote_id": "QT-20240104-001",
    "pickup_address": {
        "address_line_1": "123 Main St",
        "city": "Delhi",
        "state": "Delhi",
        "pincode": "110001",
        "landmark": "Near Metro Station"
    },
    "pickup_preferences": {
        "preferred_date": "2024-01-05",
        "preferred_time_slot": "10:00-12:00",
        "contact_person": "John Doe",
        "contact_phone": "+911234567890"
    },
    "payment_preference": "bank_transfer"
}
GET /v1/orders/{orderId}
Get order details with current status

GET /v1/orders/my
Get user's order history

PUT /v1/orders/{orderId}/cancel
Cancel an order

PUT /v1/orders/{orderId}/reschedule
Reschedule pickup

Pickup & Tracking APIs
GET /v1/pickups/{orderId}/slots
Get available pickup slots for an address

POST /v1/pickups/{orderId}/schedule
Schedule pickup for an order

GET /v1/pickups/{orderId}/track
Track pickup agent in real-time

PUT /v1/pickups/{orderId}/agent
Update assigned agent

Device Management APIs (Internal/Admin)
GET /v1/devices/{deviceId}
Get device details with full lifecycle

GET /v1/devices/imei/{imei}
Lookup device by IMEI

POST /v1/devices/{deviceId}/diagnostics
Initiate diagnostic tests

GET /v1/devices/{deviceId}/diagnostics/report
Get diagnostic report

POST /v1/devices/{deviceId}/grade
Grade device after diagnostics

POST /v1/devices/{deviceId}/repair
Create repair job

GET /v1/devices/{deviceId}/repair/status
Check repair status

POST /v1/devices/{deviceId}/qc
Initiate quality check

Inventory APIs
GET /v1/inventory/refurbished
Browse refurbished devices

Query Parameters:

category=smartphones

brand=Apple

min_price=20000

max_price=60000

grade=A

warranty=6

sort_by=price_asc

GET /v1/inventory/{inventoryId}
Get detailed inventory item

POST /v1/inventory/{inventoryId}/reserve
Reserve inventory for checkout

GET /v1/inventory/search
Search inventory with filters

Checkout & Purchase APIs
POST /v1/checkout/cart
Create shopping cart

POST /v1/checkout/shipping
Add shipping address

POST /v1/checkout/payment
Process payment

POST /v1/checkout/confirm
Confirm order

Warranty & Support APIs
GET /v1/warranties/my
Get user's active warranties

POST /v1/warranties/{warrantyId}/claim
File warranty claim

GET /v1/warranties/{warrantyId}/status
Check claim status

POST /v1/warranties/extend
Purchase extended warranty

User Profile APIs
GET /v1/users/me
Get current user profile

PUT /v1/users/me
Update user profile

GET /v1/users/me/wallet
Get wallet balance and transactions

POST /v1/users/me/kyc
Submit KYC documents

GET /v1/users/me/notifications
Get user notifications

PUT /v1/users/me/notifications/preferences
Update notification preferences

Admin & Management APIs
POST /v1/admin/warehouses
Create warehouse (Admin only)

GET /v1/admin/dashboard/stats
Get admin dashboard statistics

POST /v1/admin/technicians
Add technician (Admin only)

GET /v1/admin/reports/sales
Generate sales report

POST /v1/admin/pricing/rules
Update pricing rules

GET /v1/admin/devices/pending
Get pending devices for processing

Error Response Format
json
{
    "traceId": "REQ-123456-abcdef",
    "error": {
        "code": "ORDER_NOT_FOUND",
        "message": "Order with ID ORD-123 not found",
        "details": {
            "order_id": "ORD-123",
            "suggested_action": "Check order history or contact support"
        },
        "timestamp": "2024-01-04T10:30:00Z",
        "documentation_url": "https://docs.cashifypro.com/errors/ORDER_NOT_FOUND"
    }
}
Standard Error Codes
Code	HTTP Status	Description
AUTH_401	401	Authentication required
AUTH_403	403	Insufficient permissions
QUOTE_EXPIRED	400	Quote has expired
DEVICE_BLACKLISTED	400	Device IMEI is blacklisted
ORDER_CANCELLED	409	Order is already cancelled
INVENTORY_OUT_OF_STOCK	409	Requested inventory is out of stock
PAYMENT_FAILED	402	Payment processing failed
WAREHOUSE_FULL	503	Warehouse at capacity
DIAGNOSTIC_FAILED	500	Diagnostic tests failed
MySQL Schema Design - Cashify Pro
users
sql
CREATE TABLE users (
    id CHAR(36) PRIMARY KEY DEFAULT (UUID()),
    email VARCHAR(255) UNIQUE NOT NULL,
    phone VARCHAR(20) UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    name VARCHAR(255) NOT NULL,
    user_type ENUM('customer', 'agent', 'technician', 'warehouse_staff', 'admin', 'super_admin') NOT NULL,
    status ENUM('active', 'inactive', 'suspended', 'pending_verification') DEFAULT 'pending_verification',
    email_verified_at TIMESTAMP NULL,
    phone_verified_at TIMESTAMP NULL,
    kyc_status ENUM('pending', 'verified', 'rejected') DEFAULT 'pending',
    wallet_balance DECIMAL(10,2) DEFAULT 0.00,
    preferred_language VARCHAR(10) DEFAULT 'en',
    timezone VARCHAR(50) DEFAULT 'UTC',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_email (email),
    INDEX idx_user_type (user_type),
    INDEX idx_status (status)
);
user_profiles
sql
CREATE TABLE user_profiles (
    user_id CHAR(36) PRIMARY KEY,
    date_of_birth DATE NULL,
    gender ENUM('male', 'female', 'other') NULL,
    address_line_1 VARCHAR(255),
    address_line_2 VARCHAR(255),
    city VARCHAR(100),
    state VARCHAR(100),
    country VARCHAR(100) DEFAULT 'India',
    pincode VARCHAR(20),
    profile_image_url TEXT,
    government_id_type ENUM('aadhaar', 'pan', 'passport', 'driving_license') NULL,
    government_id_number VARCHAR(50) NULL,
    emergency_contact_name VARCHAR(255),
    emergency_contact_phone VARCHAR(20),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_city (city),
    INDEX idx_state (state)
);
roles
sql
CREATE TABLE roles (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) UNIQUE NOT NULL,
    description TEXT,
    is_system_role BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Predefined roles
INSERT INTO roles (name, description, is_system_role) VALUES
('customer', 'Platform customer who sells/buys devices', TRUE),
('pickup_agent', 'Field agent for device pickup', TRUE),
('warehouse_staff', 'Warehouse operations staff', TRUE),
('diagnostic_technician', 'Device diagnostic specialist', TRUE),
('repair_technician', 'Device repair specialist', TRUE),
('qc_inspector', 'Quality control inspector', TRUE),
('inventory_manager', 'Inventory and stock manager', TRUE),
('channel_manager', 'Multi-channel listing manager', TRUE),
('admin', 'Platform administrator', TRUE),
('super_admin', 'Super administrator with full access', TRUE);
permissions
sql
CREATE TABLE permissions (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) UNIQUE NOT NULL,
    description TEXT,
    category VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Sample permissions
INSERT INTO permissions (name, description, category) VALUES
('device:quote:generate', 'Generate device quotes', 'quote'),
('device:quote:view', 'View device quotes', 'quote'),
('order:create', 'Create sell orders', 'order'),
('order:view', 'View orders', 'order'),
('order:cancel', 'Cancel orders', 'order'),
('device:diagnose', 'Perform device diagnostics', 'diagnostic'),
('device:grade', 'Grade devices', 'grading'),
('device:repair', 'Perform device repairs', 'repair'),
('inventory:list', 'List refurbished inventory', 'inventory'),
('inventory:view', 'View inventory', 'inventory'),
('user:manage', 'Manage users', 'user_management'),
('report:view', 'View reports', 'reports');
role_permissions
sql
CREATE TABLE role_permissions (
    role_id INT,
    permission_id INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (role_id, permission_id),
    FOREIGN KEY (role_id) REFERENCES roles(id) ON DELETE CASCADE,
    FOREIGN KEY (permission_id) REFERENCES permissions(id) ON DELETE CASCADE
);
user_roles
sql
CREATE TABLE user_roles (
    user_id CHAR(36),
    role_id INT,
    assigned_by CHAR(36) NULL,
    assigned_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (user_id, role_id),
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (role_id) REFERENCES roles(id) ON DELETE CASCADE,
    FOREIGN KEY (assigned_by) REFERENCES users(id) ON DELETE SET NULL
);
devices
sql
CREATE TABLE devices (
    id CHAR(36) PRIMARY KEY DEFAULT (UUID()),
    internal_id VARCHAR(50) UNIQUE, -- Format: CASH-{WAREHOUSE}-{YEAR}-{SEQ}
    imei VARCHAR(15) UNIQUE NOT NULL,
    brand VARCHAR(50) NOT NULL,
    model VARCHAR(100) NOT NULL,
    variant VARCHAR(100),
    storage VARCHAR(20),
    color VARCHAR(50),
    original_purchase_date DATE NULL,
    carrier_lock_status ENUM('locked', 'unlocked', 'unknown') DEFAULT 'unknown',
    blacklisted BOOLEAN DEFAULT FALSE,
    blacklist_reason VARCHAR(255) NULL,
    current_status ENUM(
        'quoted', 
        'order_created', 
        'picked_up', 
        'warehouse_intake', 
        'diagnosing', 
        'graded', 
        'repair_pending', 
        'repair_in_progress', 
        'qc_check', 
        'inventory_ready', 
        'listed', 
        'reserved', 
        'sold', 
        'shipped', 
        'delivered', 
        'returned', 
        'scrapped'
    ) DEFAULT 'quoted',
    current_warehouse_id CHAR(36) NULL,
    current_location VARCHAR(255) NULL, -- Shelf/Bin location
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_imei (imei),
    INDEX idx_brand_model (brand, model),
    INDEX idx_current_status (current_status),
    INDEX idx_internal_id (internal_id)
);
quotes
sql
CREATE TABLE quotes (
    id CHAR(36) PRIMARY KEY DEFAULT (UUID()),
    quote_number VARCHAR(50) UNIQUE NOT NULL, -- Format: QT-YYYYMMDD-0001
    user_id CHAR(36) NOT NULL,
    device_brand VARCHAR(50) NOT NULL,
    device_model VARCHAR(100) NOT NULL,
    device_variant VARCHAR(100),
    storage VARCHAR(20),
    condition_details JSON NOT NULL,
    base_price DECIMAL(10,2) NOT NULL,
    deductions DECIMAL(10,2) DEFAULT 0.00,
    final_price DECIMAL(10,2) NOT NULL,
    currency VARCHAR(3) DEFAULT 'INR',
    valid_until TIMESTAMP NOT NULL,
    status ENUM('generated', 'accepted', 'expired', 'rejected') DEFAULT 'generated',
    accepted_order_id CHAR(36) NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (accepted_order_id) REFERENCES orders(id) ON DELETE SET NULL,
    INDEX idx_quote_number (quote_number),
    INDEX idx_user_id (user_id),
    INDEX idx_status (status),
    INDEX idx_valid_until (valid_until)
);
orders
sql
CREATE TABLE orders (
    id CHAR(36) PRIMARY KEY DEFAULT (UUID()),
    order_number VARCHAR(50) UNIQUE NOT NULL, -- Format: ORD-YYYYMMDD-0001
    user_id CHAR(36) NOT NULL,
    quote_id CHAR(36) NOT NULL,
    order_type ENUM('sell', 'buy') NOT NULL,
    total_amount DECIMAL(10,2) NOT NULL,
    payment_method ENUM('bank_transfer', 'upi', 'cash', 'wallet') DEFAULT 'bank_transfer',
    payment_status ENUM('pending', 'processing', 'completed', 'failed', 'refunded') DEFAULT 'pending',
    order_status ENUM(
        'created', 
        'pickup_scheduled', 
        'pickup_assigned', 
        'pickup_in_progress', 
        'pickup_completed', 
        'warehouse_received', 
        'diagnosing', 
        'graded', 
        'payment_pending', 
        'payment_processing', 
        'completed', 
        'cancelled', 
        'refunded'
    ) DEFAULT 'created',
    pickup_address JSON NOT NULL,
    pickup_scheduled_at TIMESTAMP NULL,
    pickup_completed_at TIMESTAMP NULL,
    payment_completed_at TIMESTAMP NULL,
    device_received_at TIMESTAMP NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (quote_id) REFERENCES quotes(id),
    INDEX idx_order_number (order_number),
    INDEX idx_user_id (user_id),
    INDEX idx_order_status (order_status),
    INDEX idx_payment_status (payment_status)
);
warehouses
sql
CREATE TABLE warehouses (
    id CHAR(36) PRIMARY KEY DEFAULT (UUID()),
    code VARCHAR(10) UNIQUE NOT NULL, -- e.g., DEL, BOM, BLR
    name VARCHAR(255) NOT NULL,
    address TEXT NOT NULL,
    city VARCHAR(100) NOT NULL,
    state VARCHAR(100) NOT NULL,
    country VARCHAR(100) DEFAULT 'India',
    pincode VARCHAR(20) NOT NULL,
    contact_person VARCHAR(255),
    contact_phone VARCHAR(20),
    contact_email VARCHAR(255),
    capacity INT NOT NULL, -- Max devices capacity
    current_occupancy INT DEFAULT 0,
    status ENUM('active', 'inactive', 'maintenance') DEFAULT 'active',
    manager_id CHAR(36) NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (manager_id) REFERENCES users(id),
    INDEX idx_city (city),
    INDEX idx_state (state),
    INDEX idx_status (status)
);
diagnostic_reports
sql
CREATE TABLE diagnostic_reports (
    id CHAR(36) PRIMARY KEY DEFAULT (UUID()),
    device_id CHAR(36) NOT NULL,
    conducted_by CHAR(36) NOT NULL, -- Technician ID
    battery_health INT CHECK (battery_health BETWEEN 0 AND 100),
    screen_condition ENUM('excellent', 'good', 'fair', 'poor', 'broken') NOT NULL,
    body_condition ENUM('excellent', 'good', 'fair', 'poor', 'damaged') NOT NULL,
    camera_functionality ENUM('working', 'partially_working', 'not_working') NOT NULL,
    audio_functionality ENUM('working', 'partially_working', 'not_working') NOT NULL,
    connectivity_status JSON, -- {wifi: true, bluetooth: true, cellular: true}
    detected_issues JSON, -- Array of issues
    overall_score INT CHECK (overall_score BETWEEN 0 AND 100),
    recommendations TEXT,
    report_file_url TEXT, -- PDF report
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (device_id) REFERENCES devices(id) ON DELETE CASCADE,
    FOREIGN KEY (conducted_by) REFERENCES users(id),
    INDEX idx_device_id (device_id),
    INDEX idx_overall_score (overall_score)
);
device_grades
sql
CREATE TABLE device_grades (
    id CHAR(36) PRIMARY KEY DEFAULT (UUID()),
    device_id CHAR(36) UNIQUE NOT NULL,
    grade ENUM('A+', 'A', 'B', 'C', 'D', 'F') NOT NULL,
    score INT CHECK (score BETWEEN 0 AND 100),
    physical_score INT CHECK (physical_score BETWEEN 0 AND 100),
    functional_score INT CHECK (functional_score BETWEEN 0 AND 100),
    cosmetic_score INT CHECK (cosmetic_score BETWEEN 0 AND 100),
    requires_repair BOOLEAN DEFAULT FALSE,
    repair_priority ENUM('low', 'medium', 'high', 'critical') NULL,
    estimated_repair_cost DECIMAL(10,2) NULL,
    expected_resale_price DECIMAL(10,2) NOT NULL,
    graded_by CHAR(36) NOT NULL,
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (device_id) REFERENCES devices(id) ON DELETE CASCADE,
    FOREIGN KEY (graded_by) REFERENCES users(id),
    INDEX idx_grade (grade),
    INDEX idx_requires_repair (requires_repair)
);
repair_jobs
sql
CREATE TABLE repair_jobs (
    id CHAR(36) PRIMARY KEY DEFAULT (UUID()),
    job_number VARCHAR(50) UNIQUE NOT NULL, -- Format: RJ-YYYYMMDD-0001
    device_id CHAR(36) NOT NULL,
    assigned_technician_id CHAR(36) NOT NULL,
    priority ENUM('low', 'medium', 'high', 'critical') DEFAULT 'medium',
    status ENUM(
        'created', 
        'parts_requested', 
        'parts_allocated', 
        'in_progress', 
        'completed', 
        'qc_passed', 
        'qc_failed', 
        'cancelled'
    ) DEFAULT 'created',
    issues_to_fix JSON NOT NULL,
    estimated_duration_minutes INT,
    actual_duration_minutes INT NULL,
    parts_cost DECIMAL(10,2) DEFAULT 0.00,
    labor_cost DECIMAL(10,2) DEFAULT 0.00,
    total_cost DECIMAL(10,2) GENERATED ALWAYS AS (parts_cost + labor_cost) STORED,
    start_time TIMESTAMP NULL,
    completion_time TIMESTAMP NULL,
    qc_report_id CHAR(36) NULL,
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (device_id) REFERENCES devices(id) ON DELETE CASCADE,
    FOREIGN KEY (assigned_technician_id) REFERENCES users(id),
    FOREIGN KEY (qc_report_id) REFERENCES qc_reports(id) ON DELETE SET NULL,
    INDEX idx_job_number (job_number),
    INDEX idx_device_id (device_id),
    INDEX idx_status (status),
    INDEX idx_technician_id (assigned_technician_id)
);
spare_parts
sql
CREATE TABLE spare_parts (
    id CHAR(36) PRIMARY KEY DEFAULT (UUID()),
    part_number VARCHAR(50) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    category ENUM('screen', 'battery', 'camera', 'housing', 'charging_port', 'other') NOT NULL,
    compatible_models JSON NOT NULL, -- Array of compatible device models
    supplier_id CHAR(36) NOT NULL,
    cost_price DECIMAL(10,2) NOT NULL,
    selling_price DECIMAL(10,2) NOT NULL,
    current_stock INT DEFAULT 0,
    minimum_stock_level INT DEFAULT 10,
    reorder_level INT DEFAULT 20,
    warehouse_locations JSON, -- {"DEL": 50, "BOM": 30}
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (supplier_id) REFERENCES suppliers(id),
    INDEX idx_part_number (part_number),
    INDEX idx_category (category),
    INDEX idx_compatible_models ((CAST(compatible_models AS CHAR(100)))),
    INDEX idx_is_active (is_active)
);
refurbished_inventory
sql
CREATE TABLE refurbished_inventory (
    id CHAR(36) PRIMARY KEY DEFAULT (UUID()),
    inventory_id VARCHAR(50) UNIQUE NOT NULL, -- Format: REF-{MODEL}-{SEQ}
    device_id CHAR(36) UNIQUE NOT NULL,
    grade ENUM('A+', 'A', 'B', 'C') NOT NULL,
    warehouse_id CHAR(36) NOT NULL,
    cost_price DECIMAL(10,2) NOT NULL, -- Total cost including purchase + repair
    selling_price DECIMAL(10,2) NOT NULL,
    profit_margin DECIMAL(5,2) GENERATED ALWAYS AS (
        ((selling_price - cost_price) / selling_price) * 100
    ) STORED,
    status ENUM('available', 'reserved', 'sold', 'returned', 'scrapped') DEFAULT 'available',
    warranty_months INT DEFAULT 6,
    listed_on_channels JSON DEFAULT '["cashify_website"]',
    listed_at TIMESTAMP NULL,
    sold_at TIMESTAMP NULL,
    reserved_until TIMESTAMP NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (device_id) REFERENCES devices(id) ON DELETE CASCADE,
    FOREIGN KEY (warehouse_id) REFERENCES warehouses(id),
    INDEX idx_inventory_id (inventory_id),
    INDEX idx_grade (grade),
    INDEX idx_status (status),
    INDEX idx_selling_price (selling_price)
);
warranties
sql
CREATE TABLE warranties (
    id CHAR(36) PRIMARY KEY DEFAULT (UUID()),
    warranty_number VARCHAR(50) UNIQUE NOT NULL, -- Format: WR-YYYYMMDD-0001
    inventory_id CHAR(36) NOT NULL,
    order_id CHAR(36) NOT NULL,
    user_id CHAR(36) NOT NULL,
    duration_months INT NOT NULL,
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,
    status ENUM('active', 'expired', 'cancelled', 'claim_pending', 'claim_settled') DEFAULT 'active',
    terms_conditions TEXT,
    claims_count INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (inventory_id) REFERENCES refurbished_inventory(id),
    FOREIGN KEY (order_id) REFERENCES orders(id),
    FOREIGN KEY (user_id) REFERENCES users(id),
    INDEX idx_warranty_number (warranty_number),
    INDEX idx_user_id (user_id),
    INDEX idx_status (status),
    INDEX idx_end_date (end_date)
);
MongoDB Collections - Cashify Pro
device_events
Event sourcing for device lifecycle

javascript
{
    _id: ObjectId,
    event_id: String, // UUID
    device_id: String, // UUID from MySQL
    event_type: String, // 'device_received', 'diagnostic_started', 'graded', etc.
    event_data: Object, // Event-specific data
    metadata: {
        user_id: String,
        user_type: String,
        ip_address: String,
        user_agent: String
    },
    timestamp: ISODate,
    version: Number
}
diagnostic_images
Store device images from diagnostics

javascript
{
    _id: ObjectId,
    device_id: String,
    image_type: String, // 'front', 'back', 'screen', 'defect_closeup'
    image_url: String,
    thumbnail_url: String,
    defects_detected: Array, // ML-detected defects
    metadata: {
        taken_by: String,
        taken_at: ISODate,
        camera_model: String,
        geolocation: Object
    },
    created_at: ISODate
}
activity_logs
Comprehensive activity tracking

javascript
{
    _id: ObjectId,
    actor_id: String,
    actor_type: String, // 'user', 'system', 'api'
    action: String, // 'login', 'order_created', 'device_repaired'
    entity_type: String, // 'user', 'order', 'device'
    entity_id: String,
    old_values: Object,
    new_values: Object,
    changes: Array,
    ip_address: String,
    user_agent: String,
    location: Object,
    timestamp: ISODate,
    correlation_id: String
}
notification_logs
Notification delivery tracking

javascript
{
    _id: ObjectId,
    notification_id: String,
    user_id: String,
    type: String, // 'email', 'sms', 'push', 'in_app'
    channel: String, // 'transactional', 'promotional', 'alert'
    template_id: String,
    subject: String,
    content: Object,
    status: String, // 'queued', 'sent', 'delivered', 'failed', 'read'
    delivery_attempts: Number,
    error_message: String,
    metadata: Object,
    created_at: ISODate,
    updated_at: ISODate,
    delivered_at: ISODate,
    read_at: ISODate
}
analytics_events
User behavior and analytics events

javascript
{
    _id: ObjectId,
    event_name: String, // 'page_view', 'button_click', 'quote_generated'
    user_id: String,
    session_id: String,
    properties: Object,
    device_info: {
        type: String, // 'mobile', 'tablet', 'desktop'
        os: String,
        browser: String,
        screen_resolution: String
    },
    utm_parameters: Object,
    timestamp: ISODate,
    ingested_at: ISODate
}
qc_checklists
Dynamic QC checklist storage

javascript
{
    _id: ObjectId,
    checklist_id: String,
    device_type: String, // 'smartphone', 'laptop', 'tablet'
    grade: String, // 'A', 'B', 'C'
    version: Number,
    items: [{
        item_id: String,
        description: String,
        test_method: String, // 'automated', 'manual'
        pass_criteria: String,
        weightage: Number,
        is_critical: Boolean
    }],
    created_by: String,
    created_at: ISODate,
    updated_at: ISODate,
    is_active: Boolean
}
price_history
Historical price data for analytics

javascript
{
    _id: ObjectId,
    device_model: String,
    variant: String,
    grade: String,
    source: String, // 'cashify', 'amazon', 'flipkart'
    price: Number,
    currency: String,
    timestamp: ISODate,
    metadata: {
        listing_id: String,
        seller: String,
        condition: String,
        location: String
    }
}
chat_messages
Customer support chat

javascript
{
    _id: ObjectId,
    chat_id: String,
    order_id: String,
    user_id: String,
    agent_id: String,
    message_type: String, // 'text', 'image', 'file'
    content: String,
    attachments: Array,
    sender_type: String, // 'user', 'agent', 'system'
    read_by: Array,
    delivered_at: ISODate,
    read_at: ISODate,
    created_at: ISODate
}
device_health_metrics
Time-series data for device metrics

javascript
{
    _id: ObjectId,
    device_id: String,
    metric_type: String, // 'battery_health', 'temperature', 'performance_score'
    value: Number,
    unit: String,
    recorded_at: ISODate,
    metadata: Object
}
Why This Architecture?
MySQL Usage
Transactional Integrity: Orders, payments, inventory require ACID compliance

Relationships: Complex relationships between users, orders, devices

Consistency: Financial transactions need strong consistency

Reporting: SQL is ideal for complex business reports

Mature Ecosystem: Tooling, backups, replication are well-established

MongoDB Usage
High Write Frequency: Activity logs, diagnostics, events

Schema Flexibility: Different devices need different diagnostic data

Time-series Data: Device metrics, price history

Unstructured Data: Images, chat messages, notifications

Scalability: Horizontal scaling for analytics data

Document Model: Natural fit for event sourcing and audit logs

Redis Usage
Session Storage: User sessions and JWT blacklists

Caching: Frequently accessed data (user profiles, device info)

Rate Limiting: API rate limiting

Real-time Data: Live tracking, dashboard updates

Message Queue: Lightweight task queues

Elasticsearch Usage
Search: Full-text search across devices, orders, users

Analytics: Real-time analytics and dashboards

Log Aggregation: Centralized logging and analysis

Monitoring: Performance monitoring and alerting

API Standards & Guidelines
Versioning Strategy
URL-based versioning: /v1/, /v2/

Major versions maintained for 12 months after deprecation

Version negotiation via Accept header for mobile apps

Authentication Flow
User login → Auth Service → JWT + Refresh token

All subsequent requests include Authorization: Bearer <token>

Token refresh before expiration using refresh token

Token blacklisting on logout/password change

Idempotency
All POST/PUT/PATCH requests require Idempotency-Key header

Same request with same key returns same response

Prevents duplicate operations (double payments, duplicate orders)

Rate Limiting
Tier-based rate limiting:

Public APIs: 100 requests/hour

Authenticated users: 1000 requests/hour

Partners/High-volume: 10,000 requests/hour

Rate limit headers in response:

text
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 850
X-RateLimit-Reset: 1641292800
Pagination
All list endpoints support pagination

Cursor-based pagination for large datasets

Default: 20 items per page, max 100

Response includes pagination metadata

Filtering & Sorting
Consistent query parameters:

text
GET /v1/devices?brand=Apple&model=iPhone&min_price=20000&max_price=50000&sort_by=price_asc&page=1&limit=20
Standardized filter operators: eq, neq, gt, gte, lt, lte, in, like

Elasticsearch for complex search queries

Error Handling
Standard error response format

HTTP status codes aligned with REST conventions

Detailed error codes for troubleshooting

Error documentation URL in response

Request ID for correlation

Monitoring & Observability
All requests logged with X-Request-ID

Distributed tracing with Jaeger

Structured logging in JSON format

Metrics collection for all endpoints

Alerting on error rates, latency spikes

Security Headers
text
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'self'
X-XSS-Protection: 1; mode=block
This comprehensive design for Cashify Pro addresses all aspects of a modern reverse supply chain platform, from customer-facing APIs to internal refurbishment workflows, with proper separation of concerns, scalability considerations, and industry best practices.# SYSTEM-DESIGN
