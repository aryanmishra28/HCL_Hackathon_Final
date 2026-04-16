# Retail Ordering System (Pizza, Drinks, Bread)

## Project Overview

### Objective
Build a scalable full-stack application that allows users to browse products, manage carts, place orders, and track them, while keeping backend operations secure, efficient, and maintainable.

## High-Level Architecture

```text
[ Angular Frontend ]
	-> HTTP (REST APIs)
[ ASP.NET Core Web API ]
	->
[ Service Layer (Business Logic) ]
	->
[ Repository Layer (Data Access) ]
	->
[ Entity Framework Core ]
	->
[ SQL Server Database ]
```

### Architecture Explanation
- Frontend (Angular): UI and API calls
- Controller Layer: request entry point
- Service Layer: core logic (order processing, validation)
- Repository Layer: database interaction
- EF Core: ORM for object-database mapping

## Modules

### 1. Authentication and Authorization
- Register and Login
- JWT-based authentication
- Role-based access (Admin, Customer)

### 2. Product Module
- Manage products (Pizza, Drinks, Bread)
- Categories and brands
- Admin can add, update, and delete products

### 3. Cart Module
- Add, remove, and update items
- Temporary storage before placing order

### 4. Order Module (Core)
- Place order
- Store order items
- Calculate total price
- Track order status

### 5. Inventory Module
- Maintain stock levels
- Auto-update stock after order placement

### 6. Order History Module
- View previous orders
- Reorder functionality

## Database Design (ER-Level)

### Users
| Field | Type | Key |
| --- | --- | --- |
| Id | int | PK |
| Name | string |  |
| Email | string |  |
| PasswordHash | string |  |
| Role | string |  |

### Products
| Field | Type | Key |
| --- | --- | --- |
| Id | int | PK |
| Name | string |  |
| Price | decimal |  |
| CategoryId | int |  |
| Stock | int |  |

### Categories
| Field | Type | Key |
| --- | --- | --- |
| Id | int | PK |
| Name | string |  |

### Orders
| Field | Type | Key |
| --- | --- | --- |
| Id | int | PK |
| UserId | int | FK (Users.Id) |
| TotalAmount | decimal |  |
| Status | string |  |
| CreatedAt | datetime |  |

### OrderItems
| Field | Type | Key |
| --- | --- | --- |
| Id | int | PK |
| OrderId | int | FK (Orders.Id) |
| ProductId | int | FK (Products.Id) |
| Quantity | int |  |
| Price | decimal |  |

### Relationships
- One User -> Many Orders (1:M)
- One Order -> Many OrderItems (1:M)
- One Product -> Many OrderItems (1:M)

## API Design (REST Endpoints)

### Auth APIs
```http
POST /api/auth/register
POST /api/auth/login
```

### Product APIs
```http
GET /api/products
GET /api/products/{id}
POST /api/products        (Admin)
DELETE /api/products/{id} (Admin)
```

### Cart APIs
```http
GET /api/cart
POST /api/cart/add
PUT /api/cart/update
DELETE /api/cart/remove/{id}
```

### Order APIs
```http
POST /api/orders
GET /api/orders
GET /api/orders/{id}
```

### Order History API
```http
GET /api/orders/user/{userId}
```

## Authentication Strategy

### JWT Flow
1. User logs in.
2. Server validates credentials.
3. Server generates JWT token.
4. Token is sent to frontend.
5. Frontend sends token in header:

```http
Authorization: Bearer <token>
```

### Role-Based Authorization
- Admin: manage products
- Customer: place and track orders

Example in ASP.NET Core:

```csharp
[Authorize(Roles = "Admin")]
```

## Tech Stack
- Frontend: Angular
- Backend: ASP.NET Core Web API
- ORM: Entity Framework Core
- Database: SQL Server
- Authentication: JWT

## Local Development (Backend)

From repository root:

```powershell
dotnet restore .\FoodOrdering.API\FoodOrdering.API.csproj
dotnet run --project .\FoodOrdering.API\FoodOrdering.API.csproj
```

API settings are available in:
- `FoodOrdering.API/appsettings.json`
- `FoodOrdering.API/appsettings.Development.json`
