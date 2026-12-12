# REST APIs — Complete Learning Guide

## 1. REST API Kya Hai?

REST ka full form **Representational State Transfer** hai.

REST ek architectural style hai jo define karta hai ke client aur server HTTP ke zariye kis tarah communicate karenge.

API ka full form **Application Programming Interface** hai.

REST API ki madad se frontend aur backend aapas mein data exchange karte hain.

Example:

Aap ek Food Ordering Application bana rahe hain.

- React Native frontend user se order details leta hai.
- Hono backend request receive karta hai.
- Backend database mein order save karta hai.
- Backend frontend ko JSON response return karta hai.

```text
React Native App
       |
       | HTTP Request
       |
       v
   REST API
   (Hono.js)
       |
       | Database Query
       |
       v
   PostgreSQL
       |
       | Data
       |
       v
   JSON Response
       |
       v
React Native App
```

---

## 2. REST API Kaise Work Karti Hai?

REST API client-server architecture follow karti hai.

Is process mein:

1. Client HTTP request send karta hai.
2. Server request receive karta hai.
3. Server request validate karta hai.
4. Server business logic execute karta hai.
5. Database se data read ya write hota hai.
6. Server HTTP response return karta hai.

Example:

```http
GET /api/users
```

Response:

```json
{
  "success": true,
  "message": "Users fetched successfully",
  "data": [
    {
      "id": 1,
      "name": "Hassan",
      "email": "hassan@example.com"
    },
    {
      "id": 2,
      "name": "Ali",
      "email": "ali@example.com"
    }
  ]
}
```

---

## 3. REST Architecture Ke Principles

REST architecture ke kuch important principles hain.

### 3.1 Client-Server

Client aur server separate responsibilities rakhte hain.

Client:
- UI display karta hai.
- User input receive karta hai.
- API requests send karta hai.

Server:
- Business logic handle karta hai.
- Authentication perform karta hai.
- Database operations execute karta hai.

### 3.2 Stateless

Har API request independent honi chahiye.

Server ko previous request ki temporary client state par depend nahi karna chahiye.

Example:

```http
GET /api/profile
Authorization: Bearer YOUR_ACCESS_TOKEN
```

Client har protected request ke saath authentication credentials send karta hai.

### 3.3 Cacheable

Kuch API responses cache kiye ja sakte hain.

Example:

```http
Cache-Control: public, max-age=300
```

Is ka matlab response 300 seconds tak cache kiya ja sakta hai, subject to caching rules.

### 3.4 Uniform Interface

API endpoints consistent aur predictable hone chahiye.

Good:

```http
GET    /api/users
GET    /api/users/10
POST   /api/users
PATCH  /api/users/10
DELETE /api/users/10
```

Bad:

```http
GET  /api/getAllUsers
POST /api/createNewUser
GET  /api/deleteUser/10
```

### 3.5 Layered System

Client ko yeh pata hona zaroori nahi ke request directly application server tak ja rahi hai ya kisi proxy, gateway ya load balancer ke through.

### 3.6 Code On Demand (Optional)

REST ka optional principle hai jahan server client ko executable code provide kar sakta hai.

---

## 4. HTTP Methods

REST APIs mein HTTP methods define karte hain ke server resource ke saath kya operation perform karega.

| Method | Purpose | Example |
|---|---|---|
| GET | Data retrieve karna | `/api/users` |
| POST | New resource create karna | `/api/users` |
| PUT | Resource replace/update karna | `/api/users/1` |
| PATCH | Resource ka specific part update karna | `/api/users/1` |
| DELETE | Resource delete karna | `/api/users/1` |
| HEAD | GET jaisi headers information lena | `/api/users` |
| OPTIONS | Supported communication options check karna | `/api/users` |

### GET

Users fetch karna:

```http
GET /api/users
```

### POST

New user create karna:

```http
POST /api/users
Content-Type: application/json
```

```json
{
  "name": "Hassan",
  "email": "hassan@example.com"
}
```

### PUT

Complete resource replace karna:

```http
PUT /api/users/1
```

```json
{
  "name": "Hassan Butt",
  "email": "hassan@example.com"
}
```

### PATCH

Resource ka specific field update karna:

```http
PATCH /api/users/1
```

```json
{
  "name": "Hassan Munir"
}
```

### DELETE

User delete karna:

```http
DELETE /api/users/1
```

**Important:**

- GET safe method hai.
- GET, PUT aur DELETE idempotent methods hain.
- POST generally idempotent nahi hota.
- PATCH ki idempotency implementation par depend karti hai.

---

## 5. HTTP Status Codes

HTTP status codes server ke response ka result represent karte hain.

### 2xx — Success

| Status | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 202 | Accepted |
| 204 | No Content |

### 3xx — Redirection

| Status | Meaning |
|---|---|
| 301 | Moved Permanently |
| 302 | Found |
| 304 | Not Modified |

### 4xx — Client Errors

| Status | Meaning |
|---|---|
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 409 | Conflict |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |

### 5xx — Server Errors

| Status | Meaning |
|---|---|
| 500 | Internal Server Error |
| 501 | Not Implemented |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

Example:

```json
{
  "success": false,
  "message": "User not found",
  "statusCode": 404
}
```

---

## 6. REST API Endpoints

Endpoint API ka specific URL hota hai jahan client request send karta hai.

Example:

```text
https://api.example.com/api/users
```

Is mein:

```text
https://       -> Protocol
api.example.com -> Domain
/api/users      -> Endpoint path
```

### Resource-Based Naming

REST APIs mein nouns use karna recommended hai.

Good:

```http
/api/users
/api/products
/api/orders
/api/categories
```

Avoid:

```http
/api/getUsers
/api/createProduct
/api/deleteOrder
```

### Nested Resources

Related resources ke liye nested routes use kar sakte hain.

```http
GET /api/users/10/orders
GET /api/users/10/orders/50
```

Is ka matlab:

- User 10 ke tamam orders.
- User 10 ka specific order 50.

Nested routes ko unnecessary deep nahi banana chahiye.

---

## 7. URL Parameters

REST API mein different types ke parameters use hote hain.

### 7.1 Path Parameters

Specific resource identify karne ke liye.

```http
GET /api/users/10
```

Yahan `10` user ID hai.

Hono example:

```ts
app.get("/users/:id", (c) => {
  const id = c.req.param("id");

  return c.json({
    userId: id,
  });
});
```

### 7.2 Query Parameters

Filtering, sorting aur pagination ke liye.

```http
GET /api/products?category=food&page=1&limit=10
```

Hono example:

```ts
app.get("/products", (c) => {
  const category = c.req.query("category");
  const page = Number(c.req.query("page") ?? 1);
  const limit = Number(c.req.query("limit") ?? 10);

  return c.json({
    category,
    page,
    limit,
  });
});
```

### 7.3 Request Body

POST, PUT aur PATCH requests mein data send karne ke liye.

```json
{
  "name": "Laptop",
  "price": 1200
}
```

Hono:

```ts
app.post("/products", async (c) => {
  const body = await c.req.json();

  return c.json({
    received: body,
  }, 201);
});
```

---

## 8. Request Headers

Headers request ke saath additional information send karte hain.

Example:

```http
Content-Type: application/json
Authorization: Bearer ACCESS_TOKEN
Accept: application/json
```

Common headers:

| Header | Purpose |
|---|---|
| Content-Type | Request body ka format |
| Accept | Client ka accepted response format |
| Authorization | Authentication credentials |
| Cache-Control | Caching rules |
| Origin | Request origin |
| User-Agent | Client information |

Hono example:

```ts
app.get("/headers", (c) => {
  const authorization = c.req.header("Authorization");

  return c.json({
    authorization,
  });
});
```

---

## 9. Response Structure

API responses consistent hone chahiye.

### Success Response

```json
{
  "success": true,
  "message": "User created successfully",
  "data": {
    "id": 1,
    "name": "Hassan",
    "email": "hassan@example.com"
  }
}
```

### Error Response

```json
{
  "success": false,
  "message": "Validation failed",
  "errors": [
    {
      "field": "email",
      "message": "Invalid email address"
    }
  ]
}
```

Recommended response structure:

```ts
interface ApiResponse<T> {
  success: boolean;
  message: string;
  data?: T;
  errors?: unknown;
}
```

---

## 10. CRUD Operations

CRUD ka matlab hai:

- Create
- Read
- Update
- Delete

Example: Products API

| Operation | HTTP Method | Endpoint |
|---|---|---|
| Create | POST | `/api/products` |
| Read All | GET | `/api/products` |
| Read One | GET | `/api/products/:id` |
| Update | PATCH | `/api/products/:id` |
| Delete | DELETE | `/api/products/:id` |

### Create

```ts
app.post("/products", async (c) => {
  const body = await c.req.json();

  return c.json({
    success: true,
    message: "Product created",
    data: body,
  }, 201);
});
```

### Read All

```ts
app.get("/products", (c) => {
  return c.json({
    success: true,
    data: [],
  });
});
```

### Read One

```ts
app.get("/products/:id", (c) => {
  const id = c.req.param("id");

  return c.json({
    success: true,
    data: {
      id,
      name: "Laptop",
    },
  });
});
```

### Update

```ts
app.patch("/products/:id", async (c) => {
  const id = c.req.param("id");
  const body = await c.req.json();

  return c.json({
    success: true,
    message: "Product updated",
    data: {
      id,
      ...body,
    },
  });
});
```

### Delete

```ts
app.delete("/products/:id", (c) => {
  const id = c.req.param("id");

  return c.json({
    success: true,
    message: "Product deleted",
    id,
  });
});
```

Yeh examples request handling demonstrate karte hain. Production implementation mein database queries aur validation bhi add karni hoti hain.

---

## 11. REST API Authentication

Authentication ka purpose user ki identity verify karna hai.

Common authentication methods:

1. Session-based Authentication
2. JWT Authentication
3. API Key Authentication
4. OAuth 2.0
5. OpenID Connect

### JWT Authentication

JWT ka full form JSON Web Token hai.

Typical flow:

```text
User Login
    |
    v
Send Email + Password
    |
    v
Backend Verification
    |
    v
Generate Access Token
    |
    v
Return Token
    |
    v
Client Stores Token Securely
    |
    v
Send Token With Protected Requests
    |
    v
Backend Verifies Token
    |
    v
Allow / Reject Request
```

Request:

```http
GET /api/profile
Authorization: Bearer YOUR_ACCESS_TOKEN
```

**Important:** Password ko kabhi plain text mein store nahi karna chahiye. Password hashing ke liye Argon2id ya bcrypt use karein.

Access tokens short-lived rakhein aur refresh token ko securely manage karein.

---

## 12. Authorization

Authentication aur Authorization different concepts hain.

**Authentication:** User kaun hai?

**Authorization:** User kya kar sakta hai?

Example:

```text
Admin:
- Create Product
- Update Product
- Delete Product
- View Orders

Customer:
- View Product
- Create Order
- View Own Orders
```

Role-Based Access Control (RBAC) authorization ka common approach hai.

Example:

```ts
const user = {
  id: 1,
  role: "admin",
};

if (user.role !== "admin") {
  return c.json({
    success: false,
    message: "Access denied",
  }, 403);
}
```

Production applications mein authorization middleware use karna behtar hota hai.

---

## 13. Request Validation

Client se aane wala data validate karna bohat zaroori hai.

Example:

```json
{
  "name": "",
  "email": "invalid-email",
  "age": -5
}
```

Yeh invalid data hai.

Zod ke saath validation:

```ts
import { z } from "zod";

const userSchema = z.object({
  name: z.string().min(3),
  email: z.string().email(),
  age: z.number().min(18),
});
```

Validation:

```ts
const result = userSchema.safeParse({
  name: "Hassan",
  email: "hassan@example.com",
  age: 24,
});

if (!result.success) {
  console.log(result.error.issues);
}
```

Validation ke benefits:

- Invalid data reject hota hai.
- Database errors kam hote hain.
- Application security improve hoti hai.
- Consistent API responses milte hain.

---

## 14. Pagination

Jab database mein thousands ya millions of records hon to tamam records ek request mein return nahi karne chahiye.

Pagination data ko smaller pages mein divide karti hai.

Example:

```http
GET /api/products?page=1&limit=10
```

Hono example:

```ts
app.get("/products", async (c) => {
  const page = Math.max(1, Number(c.req.query("page") ?? 1));

  const limit = Math.min(
    100,
    Math.max(1, Number(c.req.query("limit") ?? 10))
  );

  const offset = (page - 1) * limit;

  return c.json({
    page,
    limit,
    offset,
  });
});
```

Response format:

```json
{
  "success": true,
  "data": [],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 100,
    "totalPages": 10
  }
}
```

Pagination ke common types:

- Offset-based Pagination
- Cursor-based Pagination
- Keyset Pagination

Large datasets aur frequently changing data ke liye cursor-based pagination useful ho sakti hai.

---

## 15. Filtering and Sorting

API users ko specific data filter aur sort karne ki facility de sakti hai.

Filtering:

```http
GET /api/products?category=electronics
```

Multiple filters:

```http
GET /api/products?category=electronics&minPrice=100&maxPrice=1000
```

Sorting:

```http
GET /api/products?sortBy=price&order=asc
```

Search:

```http
GET /api/products?search=laptop
```

Backend mein query parameters ko validate karein aur SQL queries parameterized rakhein.

---

## 16. API Versioning

Jab API mein breaking changes introduce hon to versioning use karni chahiye.

Example:

```http
/api/v1/users
/api/v2/users
```

Versioning ke benefits:

- Old clients supported rehte hain.
- New features introduce kar sakte hain.
- Breaking changes controlled rehte hain.
- Migration easy hoti hai.

Har small change ke liye new version banana zaroori nahi.

---

## 17. Middleware

Middleware request aur response ke darmiyan execute hota hai.

Common middleware:

- Authentication
- Authorization
- Logging
- CORS
- Rate Limiting
- Request Validation
- Error Handling

Hono example:

```ts
import { Hono } from "hono";

const app = new Hono();

app.use("*", async (c, next) => {
  console.log("Request:", c.req.method, c.req.path);

  await next();
});

app.get("/", (c) => {
  return c.json({
    message: "REST API is running",
  });
});

export default app;
```

---

## 18. CORS

CORS ka full form Cross-Origin Resource Sharing hai.

Jab frontend aur backend different origins par run kar rahe hon to browser security rules ki wajah se CORS configuration required ho sakti hai.

Example:

```text
Frontend:
http://localhost:5173

Backend:
http://localhost:3000
```

Hono example:

```ts
import { cors } from "hono/cors";

app.use(
  "/api/*",
  cors({
    origin: "http://localhost:5173",
    allowMethods: ["GET", "POST", "PATCH", "DELETE"],
    allowHeaders: ["Content-Type", "Authorization"],
  })
);
```

Production mein allowed origins ko explicitly configure karein. Credentials use karte waqt wildcard origin `*` use nahi karna chahiye.

---

## 19. Error Handling

API mein errors ko centrally handle karna chahiye.

Hono example:

```ts
app.onError((err, c) => {
  console.error(err);

  return c.json({
    success: false,
    message: "Internal Server Error",
  }, 500);
});
```

404 handler:

```ts
app.notFound((c) => {
  return c.json({
    success: false,
    message: "Route not found",
  }, 404);
});
```

Production mein sensitive error details, stack traces aur database information client ko return nahi karni chahiye.

---

## 20. Rate Limiting

Rate limiting API requests ki maximum allowed frequency control karti hai.

Example:

```text
Maximum 100 requests per minute
```

Agar user limit exceed kare:

```http
HTTP/1.1 429 Too Many Requests
```

Rate limiting brute-force attacks aur API abuse ko reduce karne mein help karti hai.

Distributed applications mein Redis ya API gateway based rate limiting use ki ja sakti hai.

---

## 21. REST API Security

Production REST API mein security bohat important hai.

Important practices:

1. HTTPS use karein.
2. Input validation karein.
3. SQL injection se protect karein.
4. Authentication implement karein.
5. Authorization verify karein.
6. Rate limiting configure karein.
7. Password hashing use karein.
8. Secrets environment variables mein rakhein.
9. CORS properly configure karein.
10. Sensitive data responses mein expose na karein.
11. File uploads validate karein.
12. Dependencies updated rakhein.

Database queries ke liye parameterized queries ya ORM use karein.

---

## 22. REST API Testing

API testing ke liye different tools available hain.

- Postman
- Insomnia
- Bruno
- curl
- Vitest
- Jest

Example curl request:

```bash
curl http://localhost:3000/api/users
```

POST request:

```bash
curl -X POST http://localhost:3000/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Hassan","email":"hassan@example.com"}'
```

Testing mein check karein:

- Correct status codes
- Correct response structure
- Invalid input handling
- Authentication
- Authorization
- Database operations
- Error handling

---

## 23. REST API Documentation

API documentation developers ko endpoints aur request formats samajhne mein help karti hai.

Common documentation tools:

- OpenAPI
- Swagger UI
- Scalar
- Postman Collections

Example OpenAPI endpoint:

```yaml
paths:
  /api/users:
    get:
      summary: Get all users
      responses:
        "200":
          description: Users fetched successfully
```

Documentation mein method, endpoint, parameters, request body, response aur possible errors explain hone chahiye.

---

## 24. REST API vs GraphQL vs RPC

| Feature | REST | GraphQL | RPC |
|---|---|---|---|
| Architecture | Resource-based | Query-based | Procedure-based |
| Endpoints | Multiple | Usually one | Procedure-specific |
| Data fetching | Defined by endpoints | Client selects fields | Defined by procedure |
| HTTP methods | Commonly GET/POST/PATCH etc. | Commonly POST, sometimes GET | Depends on protocol |
| Best use | General web APIs | Flexible data queries | Action-oriented communication |

### REST

```http
GET /api/users/1
```

### GraphQL

```graphql
query {
  user(id: 1) {
    name
    email
  }
}
```

### RPC

```ts
await userService.getUserById(1);
```

Har architecture ka apna use case hai.

---

## 25. REST API with Hono

Hono ek lightweight web framework hai jo Node.js, Cloudflare Workers aur multiple JavaScript runtimes par run kar sakta hai.

Installation:

```bash
npm create hono@latest
```

Ya existing project mein:

```bash
npm install hono
```

Basic API:

```ts
import { Hono } from "hono";

const app = new Hono();

app.get("/", (c) => {
  return c.json({
    message: "REST API is running",
  });
});

app.get("/api/users", (c) => {
  return c.json({
    success: true,
    data: [],
  });
});

app.post("/api/users", async (c) => {
  const body = await c.req.json();

  return c.json({
    success: true,
    message: "User created",
    data: body,
  }, 201);
});

export default app;
```

---

## 26. Recommended Project Structure

Large REST API project ke liye modular architecture use kar sakte hain.

```text
src/
│
├── config/
│   ├── database.ts
│   └── env.ts
│
├── modules/
│   │
│   ├── users/
│   │   ├── user.routes.ts
│   │   ├── user.controller.ts
│   │   ├── user.service.ts
│   │   ├── user.repository.ts
│   │   ├── user.schema.ts
│   │   └── user.types.ts
│   │
│   ├── products/
│   │   ├── product.routes.ts
│   │   ├── product.controller.ts
│   │   ├── product.service.ts
│   │   ├── product.repository.ts
│   │   ├── product.schema.ts
│   │   └── product.types.ts
│
├── middleware/
│   ├── auth.middleware.ts
│   ├── error.middleware.ts
│   └── logger.middleware.ts
│
├── utils/
│   ├── response.ts
│   └── pagination.ts
│
├── app.ts
└── index.ts
```

### Architecture Responsibilities

**Routes:**
API endpoints define karte hain.

**Controller:**
HTTP request aur response handle karta hai.

**Service:**
Business logic implement karta hai.

**Repository:**
Database operations handle karta hai.

**Schema:**
Request data validate karta hai.

**Middleware:**
Authentication, logging aur common request processing handle karta hai.

---

## 27. Important REST API Best Practices

- Resource-based endpoint naming use karein.
- Correct HTTP methods use karein.
- Appropriate status codes return karein.
- Consistent JSON response structure rakhein.
- Request validation lazmi karein.
- Pagination implement karein.
- Authentication aur authorization separate rakhein.
- Centralized error handling use karein.
- API documentation maintain karein.
- Database queries optimize karein.
- Rate limiting implement karein.
- Production mein HTTPS use karein.
- API versioning thoughtfully use karein.
- Automated tests likhein.

---

## 28. Learning Roadmap

REST APIs seekhne ke liye is order mein topics cover karein:

1. HTTP Protocol
2. Client-Server Architecture
3. REST Architecture
4. HTTP Methods
5. HTTP Status Codes
6. Endpoints and Resources
7. Request and Response
8. Path and Query Parameters
9. CRUD Operations
10. JSON
11. Request Validation
12. Middleware
13. Authentication
14. Authorization
15. Pagination
16. Filtering and Sorting
17. Error Handling
18. CORS
19. Rate Limiting
20. API Security
21. API Testing
22. OpenAPI Documentation
23. API Versioning
24. Deployment

---

## 29. Practice Projects

REST APIs seekhne ke baad yeh projects banayein:

### Beginner
- Todo REST API
- Student Management API
- User CRUD API
- Notes API

### Intermediate
- Authentication API
- Blog REST API
- Product Management API
- Inventory Management API

### Advanced
- E-commerce REST API
- Food Ordering API
- Real-Time Chat Backend
- Multi-Tenant SaaS API
- Role-Based Admin Dashboard API

---

## 30. Official Documentation

| Technology | Documentation |
|---|---|
| REST Architectural Style | https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm |
| HTTP Semantics | https://www.rfc-editor.org/rfc/rfc9110 |
| MDN HTTP | https://developer.mozilla.org/en-US/docs/Web/HTTP |
| Hono | https://hono.dev/ |
| Zod | https://zod.dev/ |
| OpenAPI | https://spec.openapis.org/oas/latest.html |
| Postman | https://learning.postman.com/ |

---

## Conclusion

REST API modern web aur mobile applications ke backend communication ka ek widely used architectural style hai.

Agar aap React, React Native, Next.js ya kisi bhi frontend technology ke saath backend develop kar rahe hain to REST APIs, HTTP methods, authentication, validation aur database integration ki understanding bohat important hai.

**Recommended Stack:**

```text
Frontend:
React / React Native / Next.js

Backend:
Hono / Node.js

Database:
PostgreSQL

Validation:
Zod

Authentication:
JWT / Session

API Testing:
Postman / Bruno

Documentation:
OpenAPI / Swagger
```