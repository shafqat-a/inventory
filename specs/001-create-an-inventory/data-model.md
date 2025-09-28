# Data Model: Inventory Management System

**Date**: 2025-09-28
**Feature**: Multi-warehouse inventory management
**Database**: PostgreSQL 15+ with Entity Framework Core

## Core Entities

### User
Represents system users with authentication and role-based access.

**Fields:**
- `Id` (int, PK, Identity) - Primary key
- `Email` (string, 255, Unique, Not Null) - Login identifier
- `PasswordHash` (string, 500, Not Null) - BCrypt hashed password
- `FirstName` (string, 100, Not Null) - User's first name
- `LastName` (string, 100, Not Null) - User's last name
- `Role` (enum: Admin, Manager, Staff, ReadOnly) - Permission level
- `IsActive` (bool, Default: true) - Account status
- `CreatedAt` (datetime, Not Null) - Account creation timestamp
- `LastLoginAt` (datetime, Nullable) - Last successful login
- `RowVersion` (byte[], ConcurrencyToken) - Optimistic concurrency

**Relationships:**
- One-to-Many with WarehouseUser (assigned warehouses)
- One-to-Many with StockTransaction (created by)
- One-to-Many with Alert (assigned to)

**Validation Rules:**
- Email must be valid format and unique
- Password minimum 8 characters, must contain uppercase, lowercase, number
- Role must be valid enum value
- Names cannot be empty or whitespace only

**Indexes:**
- Unique index on Email
- Index on Role for authorization queries
- Index on IsActive for filtering

### Warehouse
Represents physical locations where inventory is stored.

**Fields:**
- `Id` (int, PK, Identity) - Primary key
- `Code` (string, 20, Unique, Not Null) - Short warehouse identifier
- `Name` (string, 200, Not Null) - Warehouse display name
- `Address` (string, 500, Not Null) - Physical address
- `ContactEmail` (string, 255, Nullable) - Manager contact
- `ContactPhone` (string, 20, Nullable) - Manager phone
- `IsActive` (bool, Default: true) - Operational status
- `CreatedAt` (datetime, Not Null) - Creation timestamp
- `RowVersion` (byte[], ConcurrencyToken) - Optimistic concurrency

**Relationships:**
- One-to-Many with WarehouseUser (assigned users)
- One-to-Many with WarehouseStock (stock levels)
- One-to-Many with StockTransaction (source/destination)

**Validation Rules:**
- Code must be unique and alphanumeric
- Name cannot be empty
- Address required for active warehouses
- Contact email must be valid format if provided

**Indexes:**
- Unique index on Code
- Index on IsActive for filtering
- Index on Name for searching

### Product
Represents inventory items that can be tracked across warehouses.

**Fields:**
- `Id` (int, PK, Identity) - Primary key
- `SKU` (string, 50, Unique, Not Null) - Stock Keeping Unit
- `Name` (string, 200, Not Null) - Product display name
- `Description` (string, 1000, Nullable) - Detailed description
- `Category` (string, 100, Nullable) - Product category
- `UnitOfMeasure` (string, 20, Default: "Each") - Measurement unit
- `DefaultLowStockThreshold` (int, Default: 10) - Default alert threshold
- `IsActive` (bool, Default: true) - Product status
- `CreatedAt` (datetime, Not Null) - Creation timestamp
- `RowVersion` (byte[], ConcurrencyToken) - Optimistic concurrency

**Relationships:**
- One-to-Many with WarehouseStock (stock per warehouse)
- One-to-Many with StockTransaction (product movements)

**Validation Rules:**
- SKU must be unique and not empty
- Name required and cannot be whitespace only
- DefaultLowStockThreshold must be >= 1
- UnitOfMeasure cannot be empty

**Indexes:**
- Unique index on SKU
- Index on Name for searching
- Index on Category for filtering
- Index on IsActive for filtering

### WarehouseStock
Represents current stock levels for each product in each warehouse.

**Fields:**
- `Id` (int, PK, Identity) - Primary key
- `WarehouseId` (int, FK, Not Null) - Reference to Warehouse
- `ProductId` (int, FK, Not Null) - Reference to Product
- `CurrentStock` (int, Not Null, Default: 0) - Current quantity
- `ReservedStock` (int, Not Null, Default: 0) - Reserved/allocated quantity
- `AvailableStock` (computed: CurrentStock - ReservedStock) - Available for sale
- `LowStockThreshold` (int, Nullable) - Override default threshold
- `LastUpdated` (datetime, Not Null) - Last stock change
- `RowVersion` (byte[], ConcurrencyToken) - Optimistic concurrency

**Relationships:**
- Many-to-One with Warehouse
- Many-to-One with Product
- One-to-Many with Alert (low stock alerts)

**Validation Rules:**
- WarehouseId and ProductId combination must be unique
- CurrentStock cannot be negative
- ReservedStock cannot be negative or exceed CurrentStock
- LowStockThreshold must be >= 1 if specified

**Indexes:**
- Unique composite index on (WarehouseId, ProductId)
- Index on WarehouseId for warehouse queries
- Index on ProductId for product queries
- Index on CurrentStock for low stock queries

### StockTransaction
Audit trail of all inventory movements and adjustments.

**Fields:**
- `Id` (int, PK, Identity) - Primary key
- `TransactionType` (enum: Adjustment, Sale, Purchase, Transfer, Return) - Transaction category
- `ProductId` (int, FK, Not Null) - Reference to Product
- `SourceWarehouseId` (int, FK, Nullable) - Source warehouse (for transfers)
- `DestinationWarehouseId` (int, FK, Nullable) - Destination warehouse
- `Quantity` (int, Not Null) - Quantity moved (positive/negative)
- `Reference` (string, 100, Nullable) - External reference (PO, invoice, etc.)
- `Notes` (string, 500, Nullable) - Additional information
- `CreatedBy` (int, FK, Not Null) - User who created transaction
- `CreatedAt` (datetime, Not Null) - Transaction timestamp
- `RowVersion` (byte[], ConcurrencyToken) - Optimistic concurrency

**Relationships:**
- Many-to-One with Product
- Many-to-One with User (CreatedBy)
- Many-to-One with Warehouse (SourceWarehouse)
- Many-to-One with Warehouse (DestinationWarehouse)

**Validation Rules:**
- Quantity cannot be zero
- For transfers: both source and destination required and different
- For adjustments: only destination warehouse required
- CreatedBy must reference valid active user

**Indexes:**
- Index on ProductId for product history
- Index on CreatedAt for time-based queries
- Index on TransactionType for filtering
- Composite index on (ProductId, CreatedAt) for product timeline

### Alert
System-generated notifications for low stock and other events.

**Fields:**
- `Id` (int, PK, Identity) - Primary key
- `AlertType` (enum: LowStock, OutOfStock, HighVolume) - Alert category
- `ProductId` (int, FK, Nullable) - Related product
- `WarehouseId` (int, FK, Nullable) - Related warehouse
- `Title` (string, 200, Not Null) - Alert headline
- `Message` (string, 1000, Not Null) - Detailed message
- `Severity` (enum: Info, Warning, Critical) - Priority level
- `IsResolved` (bool, Default: false) - Resolution status
- `AssignedTo` (int, FK, Nullable) - Assigned user
- `CreatedAt` (datetime, Not Null) - Alert creation
- `ResolvedAt` (datetime, Nullable) - Resolution timestamp
- `RowVersion` (byte[], ConcurrencyToken) - Optimistic concurrency

**Relationships:**
- Many-to-One with Product
- Many-to-One with Warehouse
- Many-to-One with User (AssignedTo)

**Validation Rules:**
- Title and Message cannot be empty
- ResolvedAt can only be set if IsResolved is true
- AssignedTo must reference valid active user if specified

**Indexes:**
- Index on IsResolved for filtering active alerts
- Index on CreatedAt for chronological sorting
- Index on Severity for priority filtering
- Composite index on (WarehouseId, IsResolved) for warehouse alerts

### WarehouseUser (Junction Table)
Links users to their assigned warehouses for access control.

**Fields:**
- `Id` (int, PK, Identity) - Primary key
- `UserId` (int, FK, Not Null) - Reference to User
- `WarehouseId` (int, FK, Not Null) - Reference to Warehouse
- `AssignedAt` (datetime, Not Null) - Assignment timestamp
- `AssignedBy` (int, FK, Not Null) - User who made assignment

**Relationships:**
- Many-to-One with User
- Many-to-One with Warehouse
- Many-to-One with User (AssignedBy)

**Validation Rules:**
- User and Warehouse combination must be unique
- AssignedBy must reference valid user with Admin or Manager role

**Indexes:**
- Unique composite index on (UserId, WarehouseId)
- Index on UserId for user warehouse queries
- Index on WarehouseId for warehouse user queries

## Entity Relationships Summary

```
User (1) ----< (M) WarehouseUser (M) >---- (1) Warehouse
User (1) ----< (M) StockTransaction
User (1) ----< (M) Alert

Warehouse (1) ----< (M) WarehouseStock (M) >---- (1) Product
Warehouse (1) ----< (M) StockTransaction (source)
Warehouse (1) ----< (M) StockTransaction (destination)
Warehouse (1) ----< (M) Alert

Product (1) ----< (M) StockTransaction
Product (1) ----< (M) Alert
```

## Database Schema Migrations

### Initial Schema (Migration 001)
- Create all core tables with basic structure
- Add primary keys and basic indexes
- Set up foreign key constraints

### Security Schema (Migration 002)
- Add User authentication fields
- Create role enum type
- Add WarehouseUser junction table
- Set up user assignment constraints

### Concurrency Schema (Migration 003)
- Add RowVersion fields to all entities
- Configure optimistic concurrency tokens
- Add computed columns for WarehouseStock

### Performance Schema (Migration 004)
- Add composite indexes for common queries
- Create full-text search indexes on Product names
- Add partial indexes for active records only

## Data Seeding Strategy

### Development Environment
- Create sample warehouses (3-5 locations)
- Generate test products (50-100 items)
- Create user accounts for each role
- Populate realistic stock levels
- Generate sample transactions and alerts

### Production Environment
- Create only admin user account
- No test data seeding
- Production data loaded via import tools