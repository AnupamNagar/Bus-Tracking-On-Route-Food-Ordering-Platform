# Food on Bus — Step-by-Step Implementation Plan

## Goal

Build **"Food on Bus"** step by step, so every class, method, and concept is understood before moving on.

- **Backend**: Java Spring Boot · Gradle · PostgreSQL · JWT · WebSocket
- **Frontend**: Next.js · Leaflet maps · Zustand · SockJS
- **Location**: `C:\Users\KSPL152\Desktop\food-on-bus\`

---

> [!IMPORTANT]
> We will build **one step at a time**. No step will be skipped. Each step will include explanation of the concept, the code, and why it exists before moving on.

---

## Phase 1 — Project Setup

**Goal**: Get a working Spring Boot + Gradle project talking to PostgreSQL.

| Step | What you'll learn |
|------|-------------------|
| 1.1 | What is Gradle? `build.gradle` vs `pom.xml`, `dependencies {}` block |
| 1.2 | Create Spring Boot project with Gradle at Desktop path |
| 1.3 | `settings.gradle` — project name and multi-module setup |
| 1.4 | `application.yml` — datasource, JPA, port, JWT secret |
| 1.5 | Connect to PostgreSQL, run app, verify DB connection |

---

## Phase 2 — User Authentication

**Goal**: Understand Spring Security, JWT, and build register/login APIs.

| Step | What you'll learn |
|------|-------------------|
| 2.1 | `User` entity — `@Entity`, `@Id`, `@Column`, field design |
| 2.2 | `Role` entity + `@ManyToMany` mapping with `User` |
| 2.3 | `UserRepository` — Spring Data JPA, method naming conventions |
| 2.4 | Spring Security filter chain — how every request is intercepted |
| 2.5 | `JwtUtil` — how to generate & validate a JWT token |
| 2.6 | `JwtAuthFilter` — `OncePerRequestFilter`, extracting token from header |
| 2.7 | `UserDetailsServiceImpl` — `loadUserByUsername()` |
| 2.8 | `SecurityConfig` — `@Bean`, `permitAll()`, `authenticated()`, `BCryptPasswordEncoder` |
| 2.9 | `AuthController` — `@RestController`, `@PostMapping` for register & login |
| 2.10 | `AuthService` — password encoding, token generation, service logic |
| 2.11 | Request/Response DTOs — `RegisterRequest`, `LoginRequest`, `JwtResponse` |
| 2.12 | Test with Postman — register a user, login, receive JWT |

---

## Phase 3 — Bus, Route & Stop Management

**Goal**: Model real-world bus data and expose search APIs.

| Step | What you'll learn |
|------|-------------------|
| 3.1 | `Bus` entity — operator, number, type (AC/Non-AC), status |
| 3.2 | `Route` entity — source city, destination city, route name |
| 3.3 | `Stop` entity — stop name, city, latitude, longitude |
| 3.4 | `RouteStop` entity — `@ManyToOne` to Route & Stop, sequence order, ETA offset |
| 3.5 | Repositories for all 4 entities |
| 3.6 | `BusService` — search by bus number, operator, source, destination |
| 3.7 | `BusController` — `GET /api/buses/search?query=...` |
| 3.8 | `RouteService` + `RouteController` — get ordered stops for a route |
| 3.9 | Seed data — insert sample buses, routes, stops via `data.sql` |
| 3.10 | Test all endpoints |

---

## Phase 4 — Live Bus Tracking

**Goal**: Push real-time bus coordinates to the browser using WebSocket.

| Step | What you'll learn |
|------|-------------------|
| 4.1 | What is WebSocket? STOMP protocol over SockJS — why not plain HTTP |
| 4.2 | `BusLocation` entity — bus FK, lat, lng, recorded timestamp |
| 4.3 | `WebSocketConfig` — `@EnableWebSocketMessageBroker`, `configureMessageBroker()` |
| 4.4 | `TrackingService` — save latest location, compute ETA to each upcoming stop |
| 4.5 | `TrackingController` — REST `GET /api/track/{busId}` + STOMP publish |
| 4.6 | `BusLocationSimulator` — `@Scheduled`, move bus along route every 30 s |
| 4.7 | ETA calculation — haversine distance or simple time offset from route stops |
| 4.8 | Test WebSocket via browser console or Postman WebSocket |

---

## Phase 5 — Restaurant & Menu Management

**Goal**: List restaurants near a bus stop and their menus.

| Step | What you'll learn |
|------|-------------------|
| 5.1 | `Restaurant` entity — name, address, phone, `nearStop` FK, active flag |
| 5.2 | `MenuItem` entity — name, description, price, category, `@ManyToOne` Restaurant |
| 5.3 | Repositories |
| 5.4 | `RestaurantService` — `findByStopId()`, filter active restaurants |
| 5.5 | `RestaurantController` — `GET /api/restaurants?stopId=X` |
| 5.6 | `MenuItemController` — `GET /api/restaurants/{id}/menu` |
| 5.7 | Seed restaurants and menus per stop |
| 5.8 | Test APIs |

---

## Phase 6 — Cart & Order System

**Goal**: Allow passengers to place food orders for a specific bus stop.

| Step | What you'll learn |
|------|-------------------|
| 6.1 | `Order` entity — user FK, bus FK, stop FK, status enum, payment status, total |
| 6.2 | `OrderItem` entity — order FK, menuItem FK, quantity, price snapshot |
| 6.3 | Repositories |
| 6.4 | `OrderService` — create order, calculate total, validate stop is upcoming |
| 6.5 | `OrderController` — `POST /api/orders`, `GET /api/orders/{id}` |
| 6.6 | DTOs — `PlaceOrderRequest`, `OrderItemRequest`, `OrderResponse` |
| 6.7 | Validation — `@Valid`, `@NotNull`, custom business rule checks |
| 6.8 | Test order placement |

---

## Phase 7 — Payment Integration

**Goal**: Handle payment initiation and confirmation (mock gateway).

| Step | What you'll learn |
|------|-------------------|
| 7.1 | `Payment` entity — order FK, amount, gateway txn ID, status, timestamp |
| 7.2 | `PaymentService` — initiate (generate txnId), confirm, fail flow |
| 7.3 | `PaymentController` — `POST /api/payments/initiate`, `POST /api/payments/confirm` |
| 7.4 | Update `Order.paymentStatus` after payment success |
| 7.5 | Test payment flow: initiate → confirm → order marked CONFIRMED |

---

## Phase 8 — Order Tracking & Status Lifecycle

**Goal**: Move orders through statuses and push updates to the user in real time.

| Step | What you'll learn |
|------|-------------------|
| 8.1 | `OrderStatus` enum — `PLACED → CONFIRMED → PREPARING → AGENT_ASSIGNED → DELIVERED` |
| 8.2 | `OrderService.updateStatus()` — validate transitions |
| 8.3 | Admin endpoint `PATCH /api/orders/{id}/status` — advance status |
| 8.4 | Broadcast status change via WebSocket to user's personal topic |
| 8.5 | Test full lifecycle from browser |

---

## Phase 9 — Delivery Coordination

**Goal**: Assign a delivery agent and give them bus ETA + passenger info.

| Step | What you'll learn |
|------|-------------------|
| 9.1 | `DeliveryAgent` entity — name, phone, city, available flag |
| 9.2 | `DeliveryTask` entity — agent FK, order FK, assignedAt, status |
| 9.3 | `DeliveryService` — find nearest available agent, assign task, notify |
| 9.4 | `DeliveryController` — `POST /api/delivery/assign`, `GET /api/delivery/tasks` |
| 9.5 | Test assignment + verify agent gets order + bus ETA info |

---

## Phase 10 — Exception Handling & Validation

**Goal**: Make the API robust and return clean, consistent error responses.

| Step | What you'll learn |
|------|-------------------|
| 10.1 | `GlobalExceptionHandler` — `@ControllerAdvice`, `@ExceptionHandler` |
| 10.2 | Custom exceptions — `ResourceNotFoundException`, `InvalidOrderException` |
| 10.3 | Bean Validation — `@Valid` on controllers, `@NotBlank`, `@Min` on DTOs |
| 10.4 | `ApiResponse<T>` wrapper — standard success/error response format |

---

## Phase 11 — Frontend (Next.js)

**Goal**: Build all pages step by step, connecting to the backend APIs.

| Step | What you'll build |
|------|-------------------|
| 11.1 | Next.js project setup, folder structure, Tailwind/CSS, Axios config |
| 11.2 | Zustand store — auth state (token, user), cart state |
| 11.3 | Login & Register pages — forms, JWT storage, protected routes |
| 11.4 | Home page — animated hero + bus search form |
| 11.5 | Bus Tracking page — Leaflet map, bus marker, WebSocket location updates |
| 11.6 | Stops + ETA sidebar — upcoming stops list, ETA countdown |
| 11.7 | Restaurant listing page — cards per stop |
| 11.8 | Menu + Cart page — add to cart, quantity controls |
| 11.9 | Checkout page — order summary, mock payment form |
| 11.10 | Order Tracking page — status stepper, WebSocket live updates |

---

## Phase 12 — Final Review & README

**Goal**: Tie everything together and document the project.

| Step | What you'll do |
|------|----------------|
| 12.1 | End-to-end test — register → search bus → track → order → delivered |
| 12.2 | Write `README.md` — setup instructions, env vars, how to run |

---

## Verification Plan

After each phase is complete:
- ✅ REST API tested via Postman/curl
- ✅ WebSocket tested via browser console
- ✅ Frontend page visually verified in browser

