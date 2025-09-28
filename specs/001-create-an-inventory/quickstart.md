# Quickstart: Inventory Management System

**Date**: 2025-09-28
**Feature**: Multi-warehouse inventory management
**Prerequisites**: .NET Core 9.0+, PostgreSQL 15+, Node.js 18+ (for frontend tooling)

## Quick Start Guide

### 1. Environment Setup

```bash
# Clone and navigate to project
cd /path/to/inventory

# Create backend solution
mkdir backend && cd backend
dotnet new sln -n InventoryManagement

# Create projects
dotnet new webapi -n InventoryApi -o src/InventoryApi
dotnet new classlib -n InventoryCore -o src/InventoryCore
dotnet new classlib -n InventoryData -o src/InventoryData
dotnet new classlib -n InventoryShared -o src/InventoryShared

# Add projects to solution
dotnet sln add src/InventoryApi/InventoryApi.csproj
dotnet sln add src/InventoryCore/InventoryCore.csproj
dotnet sln add src/InventoryData/InventoryData.csproj
dotnet sln add src/InventoryShared/InventoryShared.csproj

# Create test projects
dotnet new xunit -n InventoryApi.Tests -o tests/InventoryApi.Tests
dotnet new xunit -n InventoryCore.Tests -o tests/InventoryCore.Tests
dotnet new xunit -n InventoryData.Tests -o tests/InventoryData.Tests
dotnet sln add tests/InventoryApi.Tests/InventoryApi.Tests.csproj
dotnet sln add tests/InventoryCore.Tests/InventoryCore.Tests.csproj
dotnet sln add tests/InventoryData.Tests/InventoryData.Tests.csproj

# Setup frontend structure
cd ../
mkdir frontend && cd frontend
mkdir -p src/{js,css,pages,components}
mkdir -p tests/jest

# Install frontend dependencies
npm init -y
npm install jquery@3.7.1 bootstrap@5.3.0 @fortawesome/fontawesome-free
npm install --save-dev jest jsdom
```

### 2. Database Setup

```bash
# Install PostgreSQL (Ubuntu/Debian)
sudo apt-get install postgresql postgresql-contrib

# Create database and user
sudo -u postgres psql
CREATE DATABASE inventory_management;
CREATE USER inventory_user WITH PASSWORD 'your_secure_password';
GRANT ALL PRIVILEGES ON DATABASE inventory_management TO inventory_user;
\q

# Test connection
psql -h localhost -U inventory_user -d inventory_management
```

### 3. Backend Configuration

**backend/src/InventoryApi/appsettings.json**:
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Database=inventory_management;Username=inventory_user;Password=your_secure_password"
  },
  "JwtSettings": {
    "SecretKey": "your-256-bit-secret-key-here",
    "Issuer": "InventoryManagement",
    "Audience": "InventoryManagement",
    "ExpirationHours": 4
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.EntityFrameworkCore.Database.Command": "Information"
    }
  }
}
```

### 4. Essential NuGet Packages

```bash
cd backend/src/InventoryApi
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
dotnet add package Microsoft.AspNetCore.Identity.EntityFrameworkCore
dotnet add package Swashbuckle.AspNetCore

cd ../InventoryData
dotnet add package Microsoft.EntityFrameworkCore
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
dotnet add package Microsoft.EntityFrameworkCore.Tools

cd ../InventoryCore
dotnet add package BCrypt.Net-Next
dotnet add package System.ComponentModel.Annotations
```

### 5. Run the Application

```bash
# Start backend API
cd backend/src/InventoryApi
dotnet run

# In another terminal, serve frontend
cd frontend
python3 -m http.server 8080
# Or use Node.js serve
npx serve src -p 8080
```

### 6. Test the System

#### Authentication Test
```bash
# Register first admin user
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@example.com",
    "password": "AdminPass123!",
    "firstName": "System",
    "lastName": "Administrator",
    "role": "Admin"
  }'

# Login to get JWT token
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@example.com",
    "password": "AdminPass123!"
  }'
```

#### Create Test Data
```bash
# Save the JWT token from login response
export JWT_TOKEN="your_jwt_token_here"

# Create a warehouse
curl -X POST http://localhost:5000/api/warehouses \
  -H "Authorization: Bearer $JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "code": "WH001",
    "name": "Main Warehouse",
    "address": "123 Storage Lane, City, State 12345",
    "contactEmail": "warehouse@example.com"
  }'

# Create a product
curl -X POST http://localhost:5000/api/products \
  -H "Authorization: Bearer $JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "sku": "PROD001",
    "name": "Sample Product",
    "description": "A test product for inventory management",
    "category": "Electronics",
    "defaultLowStockThreshold": 10
  }'

# Add initial stock
curl -X POST http://localhost:5000/api/stock/adjust \
  -H "Authorization: Bearer $JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "productId": 1,
    "warehouseId": 1,
    "quantityChange": 100,
    "transactionType": "Purchase",
    "notes": "Initial stock load",
    "rowVersion": ""
  }'
```

### 7. Verify Core Functionality

#### Check Stock Levels
```bash
# Get all stock levels
curl -X GET "http://localhost:5000/api/stock" \
  -H "Authorization: Bearer $JWT_TOKEN"

# Get stock for specific warehouse
curl -X GET "http://localhost:5000/api/stock?warehouseId=1" \
  -H "Authorization: Bearer $JWT_TOKEN"

# Check for low stock items
curl -X GET "http://localhost:5000/api/stock?lowStockOnly=true" \
  -H "Authorization: Bearer $JWT_TOKEN"
```

#### Test Stock Transfer
```bash
# Create second warehouse first
curl -X POST http://localhost:5000/api/warehouses \
  -H "Authorization: Bearer $JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "code": "WH002",
    "name": "Secondary Warehouse",
    "address": "456 Distribution Ave, City, State 12345"
  }'

# Transfer stock between warehouses
curl -X POST http://localhost:5000/api/stock/transfer \
  -H "Authorization: Bearer $JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "productId": 1,
    "sourceWarehouseId": 1,
    "destinationWarehouseId": 2,
    "quantity": 25,
    "notes": "Stock rebalancing",
    "sourceRowVersion": "",
    "destinationRowVersion": ""
  }'
```

## Frontend Quick Test

1. Open browser to `http://localhost:8080`
2. Navigate to login page
3. Enter admin credentials: `admin@example.com` / `AdminPass123!`
4. Verify dashboard loads with warehouse and product data
5. Test stock adjustment functionality
6. Test product search and filtering
7. Verify alert notifications for low stock

## Performance Validation

### Database Performance
```sql
-- Check query performance
EXPLAIN ANALYZE SELECT * FROM warehouse_stock
WHERE warehouse_id = 1 AND current_stock < low_stock_threshold;

-- Monitor connection count
SELECT count(*) FROM pg_stat_activity WHERE state = 'active';
```

### Load Testing
```bash
# Install Apache Bench
sudo apt-get install apache2-utils

# Test authentication endpoint
ab -n 1000 -c 50 -p login.json -T application/json \
   http://localhost:5000/api/auth/login

# Test stock lookup (with JWT header)
ab -n 5000 -c 100 -H "Authorization: Bearer $JWT_TOKEN" \
   http://localhost:5000/api/stock
```

## Development Workflow

### 1. TDD Approach
```bash
# Run all tests
cd backend && dotnet test

# Run specific test project
dotnet test tests/InventoryCore.Tests/

# Run with coverage
dotnet test --collect:"XPlat Code Coverage"

# Frontend tests
cd frontend && npm test
```

### 2. Database Migrations
```bash
# Add new migration
cd backend/src/InventoryApi
dotnet ef migrations add "DescriptiveName" --project ../InventoryData

# Update database
dotnet ef database update --project ../InventoryData

# Generate migration script
dotnet ef migrations script --project ../InventoryData
```

### 3. API Documentation
- Swagger UI: `http://localhost:5000/swagger`
- OpenAPI spec: `http://localhost:5000/swagger/v1/swagger.json`

## Troubleshooting

### Common Issues

**Database Connection Failed**:
```bash
# Check PostgreSQL service
sudo systemctl status postgresql
sudo systemctl start postgresql

# Verify connection string in appsettings.json
# Check firewall rules for port 5432
```

**JWT Token Issues**:
```bash
# Verify JWT secret is at least 256 bits (32 characters)
# Check token expiration time
# Validate issuer/audience configuration
```

**Frontend CORS Errors**:
```csharp
// In Program.cs, add CORS policy
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowFrontend",
        policy => policy.WithOrigins("http://localhost:8080")
                        .AllowAnyHeader()
                        .AllowAnyMethod());
});
```

### Monitoring

**Health Checks**:
- API Health: `http://localhost:5000/health`
- Database connectivity: Check Entity Framework logs
- JWT validation: Monitor authentication failures

**Performance Metrics**:
- Response times: Use Application Insights or similar
- Database query performance: PostgreSQL slow query log
- Memory usage: dotnet-counters or performance profiler

## Next Steps

1. **Run `/tasks`** - Generate detailed implementation tasks
2. **Implement authentication** - Start with user registration/login
3. **Build core entities** - Products, warehouses, stock models
4. **Create API endpoints** - Following OpenAPI contracts
5. **Develop frontend components** - jQuery-based UI components
6. **Add reporting features** - Stock reports and analytics
7. **Performance optimization** - Caching, indexing, connection pooling
8. **Production deployment** - Docker, environment configuration

This quickstart provides the foundation for developing and testing the inventory management system following the specified requirements and technical stack.