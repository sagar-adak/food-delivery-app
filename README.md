# UniCuisine — Food Ordering System

A full-stack food ordering application built with React, Node.js, Express, and MongoDB. The system implements customer authentication, food catalog management, shopping cart operations, cash-on-delivery checkout, order persistence, and role-based administrative access.

The application separates client-side presentation, REST API routing, authentication middleware, business logic, and database persistence into distinct layers.

**Delivered:** customer authentication, food catalog browsing, administrative CRUD operations, shopping cart management, checkout, order history, and cloud deployment.

This repository represents a full-stack engineering portfolio project rather than a production-certified food delivery platform.

## Application Deployment

| Component | Platform | Endpoint |
|---|---|---|
| Frontend | Vercel | [Live Application](https://food-delivery-app-nine-pi.vercel.app) |
| Backend | Render | [REST API](https://food-delivery-backend-xdvx.onrender.com) |
| Database | MongoDB Atlas | Cloud-hosted database |

## System Architecture

The application follows a layered client-server architecture with a REST-based communication model.

```mermaid
flowchart TD
    U[Customer] --> F[React Frontend]
    A[Administrator] --> F
    F --> C[React Context API]
    F --> R[Express REST API]
    R --> M[Authentication and Authorization]
    M --> B[Application Controllers]
    R --> B
    B --> D[Mongoose Models]
    D --> DB[(MongoDB)]
    C --> L[Browser Local Storage]
```

| Layer | Responsibility |
|---|---|
| Presentation | Customer interface, checkout, and administrative pages |
| State Management | Authentication state and shopping cart state |
| API Routing | HTTP endpoint definitions and request dispatch |
| Middleware | JWT verification and role-based authorization |
| Controllers | Authentication, catalog, cart, and order operations |
| Persistence | MongoDB document storage through Mongoose |

## Application Modules

| Module | Responsibility |
|---|---|
| Authentication | Customer registration, login, password hashing, and JWT generation |
| Authorization | Protected endpoints and administrator access control |
| Food Catalog | Food discovery, item details, categories, and pricing |
| Shopping Cart | Item selection, quantity management, and cart persistence |
| Checkout | Delivery information and order submission |
| Order Management | Order creation, persistence, and customer order history |
| Administration | Food catalog creation, modification, and deletion |

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | React 19, Vite |
| Styling | Tailwind CSS 4 |
| Client Routing | React Router |
| State Management | React Context API |
| UI Interactions | Framer Motion, Lucide React |
| Backend | Node.js, Express 5 |
| Database | MongoDB |
| ODM | Mongoose |
| Authentication | JSON Web Token |
| Password Security | bcryptjs |
| Configuration | dotenv |
| Deployment | Vercel, Render, MongoDB Atlas |
| Version Control | Git, GitHub |

## Authentication and Authorization

The application uses token-based authentication with server-side role verification.

```mermaid
sequenceDiagram
    participant U as Customer
    participant F as React Client
    participant A as Express API
    participant D as MongoDB

    U->>F: Submit login credentials
    F->>A: POST /api/users/login
    A->>D: Retrieve user account
    D-->>A: User record
    A->>A: Verify password using bcrypt
    A->>A: Generate signed JWT
    A-->>F: User information and token
    F->>A: Protected request with Bearer token
    A->>A: Verify token
    A->>D: Retrieve authenticated user
    A-->>F: Authorized response
```

The authorization model defines two application roles.

| Capability | Customer | Administrator |
|---|---|---|
| Browse food catalog | Yes | Yes |
| Manage shopping cart | Yes | Yes |
| Place orders | Yes | Yes |
| View personal orders | Yes | Yes |
| Create food items | No | Yes |
| Update food items | No | Yes |
| Delete food items | No | Yes |

Administrative operations are protected at the API layer rather than relying exclusively on frontend route restrictions.

## Shopping Cart Architecture

The application currently provides two cart implementations:

- Client-side cart state managed through React Context API and browser local storage.
- Database-backed cart endpoints implemented using Express and MongoDB.

The storefront currently uses the client-side implementation as its primary cart workflow. The backend cart module provides authenticated operations for retrieving, adding, updating, and removing cart items.

Synchronizing the storefront with the database-backed cart remains a planned architectural improvement.

## Order Lifecycle

The current order workflow supports cash-on-delivery checkout and customer-specific order persistence.

```mermaid
sequenceDiagram
    participant U as Customer
    participant F as React Client
    participant A as Order Controller
    participant D as MongoDB

    U->>F: Select food items
    F->>F: Update cart and calculate summary
    U->>F: Submit delivery information
    F->>A: POST /api/orders
    A->>A: Process authenticated request
    A->>D: Persist order document
    D-->>A: Created order
    A->>D: Clear database cart if present
    A-->>F: Order confirmation
    F->>F: Clear client-side cart
    U->>F: View order history
    F->>A: GET /api/orders/myorders
    A->>D: Retrieve customer orders
    D-->>A: Order records
    A-->>F: Order history
```

Each order stores:

- Customer reference
- Ordered food items
- Item quantities and prices
- Delivery address
- Payment method
- Tax and delivery charges
- Total order amount
- Order status
- Creation and modification timestamps

The order schema also contains payment and delivery metadata for future extensions.

The current checkout implementation uses cash on delivery. Online payment processing, payment verification, and administrative order-status transitions are not implemented.

## Database Design

The persistence layer consists of four primary Mongoose models.

| Model | Responsibility | Relationships |
|---|---|---|
| User | Account information, credentials, and roles | Referenced by Cart and Order |
| Food | Catalog information, pricing, and review metadata | Referenced by Cart and Order |
| Cart | Customer-specific cart and selected items | References User and Food |
| Order | Order details, delivery information, and status | References User and Food |

```mermaid
erDiagram
    USER ||--o{ CART : owns
    USER ||--o{ ORDER : places
    CART ||--o{ CART_ITEM : contains
    FOOD ||--o{ CART_ITEM : references
    ORDER ||--o{ ORDER_ITEM : contains
    FOOD ||--o{ ORDER_ITEM : references

    USER {
        ObjectId id
        string name
        string email
        string password
        string role
    }

    FOOD {
        ObjectId id
        string name
        string category
        string description
        string image
        number price
        number rating
    }

    CART {
        ObjectId id
        ObjectId user
    }

    CART_ITEM {
        ObjectId food
        string name
        number price
        number qty
    }

    ORDER {
        ObjectId id
        ObjectId user
        string paymentMethod
        number totalPrice
        string orderStatus
        boolean isPaid
        boolean isDelivered
    }

    ORDER_ITEM {
        ObjectId product
        string name
        number qty
        number price
    }
```

Cart items and order items are embedded subdocuments within their respective parent documents.

Order items retain submitted names and prices alongside food references, allowing order records to preserve item-level information independently of subsequent catalog changes.

The food schema includes review and rating metadata. A dedicated review submission workflow remains future work.

## REST API Reference

Protected endpoints require a valid JWT in the Authorization header.

```http
Authorization: Bearer <access_token>
```

### Authentication

| Method | Endpoint | Access | Responsibility |
|---|---|---|---|
| POST | `/api/users/register` | Public | Register customer |
| POST | `/api/users/login` | Public | Authenticate customer |

### Food Catalog

| Method | Endpoint | Access | Responsibility |
|---|---|---|---|
| GET | `/api/foods` | Public | Retrieve food catalog |
| GET | `/api/foods/:id` | Public | Retrieve food details |
| POST | `/api/foods` | Admin | Create food item |
| PUT | `/api/foods/:id` | Admin | Update food item |
| DELETE | `/api/foods/:id` | Admin | Delete food item |

### Shopping Cart

| Method | Endpoint | Access | Responsibility |
|---|---|---|---|
| GET | `/api/cart` | Authenticated | Retrieve customer cart |
| POST | `/api/cart/add` | Authenticated | Add food to cart |
| PUT | `/api/cart/update` | Authenticated | Update item quantity |
| DELETE | `/api/cart/remove` | Authenticated | Remove cart item |

### Orders

| Method | Endpoint | Access | Responsibility |
|---|---|---|---|
| POST | `/api/orders` | Authenticated | Create customer order |
| GET | `/api/orders/myorders` | Authenticated | Retrieve customer order history |

### Administration

| Method | Endpoint | Access | Responsibility |
|---|---|---|---|
| POST | `/api/admin/foods` | Admin | Create food item |
| PUT | `/api/admin/foods/:id` | Admin | Update food item |
| DELETE | `/api/admin/foods/:id` | Admin | Delete food item |

### Application Status

| Method | Endpoint | Access | Responsibility |
|---|---|---|---|
| GET | `/` | Public | Basic API availability response |

## Repository Structure

```text
food-delivery-app/
├── backend/
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   │   ├── userController.js
│   │   ├── foodController.js
│   │   ├── cartController.js
│   │   └── orderController.js
│   ├── middleware/
│   │   └── authMiddleware.js
│   ├── models/
│   │   ├── userModel.js
│   │   ├── foodModel.js
│   │   ├── cartModel.js
│   │   └── orderModel.js
│   ├── routes/
│   │   ├── userRoutes.js
│   │   ├── foodRoutes.js
│   │   ├── cartRoutes.js
│   │   ├── orderRoutes.js
│   │   └── adminRoutes.js
│   ├── utils/
│   │   └── generateToken.js
│   ├── seeder.js
│   ├── server.js
│   └── package.json
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   │   └── admin/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── vercel.json
│   ├── vite.config.js
│   └── package.json
│
├── .gitignore
└── README.md
```

## Engineering Decisions

| Decision | Rationale |
|---|---|
| Layered backend architecture | Separates routing, request processing, authentication, and persistence |
| REST-based communication | Maintains a clear interface between frontend and backend |
| MongoDB document modeling | Supports embedded cart items and order snapshots |
| JWT authentication | Enables authenticated API requests using signed tokens |
| Backend role verification | Prevents unauthorized administrative catalog modifications |
| React Context API | Provides shared authentication and cart state without additional state-management dependencies |
| Separate frontend and backend deployment | Allows independent deployment and configuration of application components |
| Environment-based configuration | Separates application configuration from source code |

## Security Considerations

The current implementation includes:

- Password hashing using bcrypt.
- Signed JWT authentication with token expiration.
- Server-side authorization for administrative endpoints.
- Customer-specific order retrieval.
- Environment-based database and JWT configuration.
- Explicit CORS origin configuration.
- JSON-based error responses.
- Production-mode suppression of error stack traces.

These controls provide a foundational security model. Additional validation, token lifecycle management, rate limiting, and security testing are required before production use.

## Quick Start

Node.js 22.12 or later, npm, Git, and a MongoDB instance are recommended.

### Clone the repository

```bash
git clone https://github.com/sagar-adak/food-delivery-app.git
cd food-delivery-app
```

### Backend setup

```bash
cd backend
npm install
```

Create a `.env` file inside the backend directory.

```env
PORT=5000
MONGO_URI=<mongodb_connection_string>
JWT_SECRET=<strong_random_secret>
NODE_ENV=development
```

Start the backend development server.

```bash
npm run dev
```

Alternatively, start without Nodemon.

```bash
npm start
```

### Frontend setup

Open a separate terminal from the repository root.

```bash
cd frontend
npm install
```

Create a `.env` file inside the frontend directory.

```env
VITE_API_URL=http://localhost:5000
```

Start the frontend development server.

```bash
npm run dev
```

### Local application endpoints

| Component | Default Endpoint |
|---|---|
| Frontend | `http://localhost:5173` |
| Backend | `http://localhost:5000` |

The backend port can be configured through the environment.

Database credentials and JWT secrets must remain server-side and must not be committed to version control.

## Development Dataset

The repository includes a food catalog seeder for local development.

```bash
cd backend
node seeder.js
```

The seeder removes existing food documents before inserting the development dataset. Run it only against a disposable development database.

## Build and Verification

The frontend provides ESLint and production build commands.

```bash
cd frontend
npm run lint
npm run build
```

Automated backend unit tests, API integration tests, and end-to-end test suites are not currently implemented.

The existing backend test script is a placeholder and should not be interpreted as a passing automated test suite.

## Reviewer Walkthrough

The following workflow provides a starting point for reviewing the application:

1. Register a customer account.
2. Browse the available food catalog.
3. Open an individual food item.
4. Add items to the shopping cart.
5. Modify item quantities.
6. Submit delivery information.
7. Place a cash-on-delivery order.
8. Review the persisted order through the order history page.

Administrative catalog operations require an account with the administrator role.

## Current Limitations

The current implementation has the following engineering limitations:

- Order prices and totals are accepted from the client rather than independently recalculated from authoritative catalog data.
- Frontend cart state is not synchronized with the database-backed cart.
- Order persistence and database cart clearing are separate operations without a shared database transaction.
- Checkout uses predefined city, postal code, and country values.
- Online payment processing and payment reconciliation are not implemented.
- Administrative order-status management is not implemented.
- Review submission endpoints are not implemented.
- Automated integration testing and operational monitoring remain future work.

These limitations define the boundary between the current portfolio implementation and a production-oriented commerce system.

## Engineering Roadmap

The following phases outline planned improvements to application correctness, security, reliability, and operational readiness.

| Phase | Engineering Focus | Status |
|---|---|---|
| P1 | Server-side pricing, quantity validation, and order integrity | Planned |
| P2 | Database-backed cart synchronization | Planned |
| P3 | Transactional order processing and duplicate-order prevention | Planned |
| P4 | Authentication hardening and centralized request validation | Planned |
| P5 | Administrative order lifecycle and delivery-status management | Planned |
| P6 | Online payment integration and payment verification | Planned |
| P7 | Customer reviews and catalog search optimization | Planned |
| P8 | Automated API and integration testing | Planned |
| P9 | Docker-based development and CI/CD pipelines | Planned |
| P10 | Rate limiting, structured logging, and operational monitoring | Planned |

The roadmap tracks future engineering improvements. Planned capabilities are not represented as completed functionality.

## Author

**Sagar Adak**

[GitHub Profile](https://github.com/sagar-adak)
