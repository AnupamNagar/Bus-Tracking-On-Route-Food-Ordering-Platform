# Food on Bus — Step-by-Step Learning Checklist

## ✅ Phase 0: Plan & Understand
- [x] Define platform goal and architecture
- [x] Choose tech stack (Spring Boot + Gradle + PostgreSQL + Next.js)
- [x] Update plan: Desktop path + Gradle build
- [/] Restructure plan as a step-by-step learning guide

---

## 🔨 Phase 1: Project Setup
- [ ] Step 1.1 — Understand what Gradle is and how `build.gradle` works
- [ ] Step 1.2 — Create Spring Boot project with Gradle at Desktop path
- [ ] Step 1.3 — Understand `settings.gradle` and project structure
- [ ] Step 1.4 — Configure `application.yml` (DB, port, JWT secret)
- [ ] Step 1.5 — Connect to PostgreSQL, verify connection

---

## 🔐 Phase 2: User Authentication
- [ ] Step 2.1 — Create `User` entity (fields, annotations)
- [ ] Step 2.2 — Create `Role` entity + `UserRole` mapping
- [ ] Step 2.3 — Create `UserRepository` (JPA, method naming)
- [ ] Step 2.4 — Understand Spring Security filter chain
- [ ] Step 2.5 — Create `JwtUtil` class (generate + validate token)
- [ ] Step 2.6 — Create `JwtAuthFilter` (OncePerRequestFilter)
- [ ] Step 2.7 — Create `UserDetailsServiceImpl`
- [ ] Step 2.8 — Create `SecurityConfig` (permitAll vs authenticated)
- [ ] Step 2.9 — Create `AuthController` (register + login endpoints)
- [ ] Step 2.10 — Create `AuthService` (BCrypt password, JWT response)
- [ ] Step 2.11 — Create request/response DTOs
- [ ] Step 2.12 — Test auth endpoints

---

## 🚌 Phase 3: Bus, Route & Stop Management
- [ ] Step 3.1 — Create `Bus` entity (number, operator, status)
- [ ] Step 3.2 — Create `Route` entity (source, destination, name)
- [ ] Step 3.3 — Create `Stop` entity (name, city, lat/lng)
- [ ] Step 3.4 — Create `RouteStop` entity (route ↔ stop mapping, order, ETA)
- [ ] Step 3.5 — Create repositories for all entities
- [ ] Step 3.6 — Create `BusService` (search by number/operator/source/dest)
- [ ] Step 3.7 — Create `BusController` (search endpoint)
- [ ] Step 3.8 — Create `RouteService` + `RouteController` (get stops for route)
- [ ] Step 3.9 — Seed sample data (buses, routes, stops)
- [ ] Step 3.10 — Test bus search + route/stop APIs

---

## 🗺️ Phase 4: Live Bus Tracking
- [ ] Step 4.1 — Understand WebSockets and STOMP protocol
- [ ] Step 4.2 — Create `BusLocation` entity (bus, lat, lng, timestamp)
- [ ] Step 4.3 — Create `WebSocketConfig` (configure STOMP broker)
- [ ] Step 4.4 — Create `TrackingService` (save + broadcast location)
- [ ] Step 4.5 — Create `TrackingController` (REST + WebSocket endpoints)
- [ ] Step 4.6 — Create `BusLocationSimulator` (@Scheduled task)
- [ ] Step 4.7 — Calculate ETA for upcoming stops
- [ ] Step 4.8 — Test WebSocket with a browser/Postman

---

## 🍽️ Phase 5: Restaurant & Menu Management
- [ ] Step 5.1 — Create `Restaurant` entity (name, address, nearStop FK)
- [ ] Step 5.2 — Create `MenuItem` entity (name, price, category, available)
- [ ] Step 5.3 — Create repositories
- [ ] Step 5.4 — Create `RestaurantService` (list by stopId)
- [ ] Step 5.5 — Create `RestaurantController` (list + detail endpoints)
- [ ] Step 5.6 — Create `MenuItemController` (list by restaurant)
- [ ] Step 5.7 — Seed restaurants and menus for stops
- [ ] Step 5.8 — Test restaurant/menu APIs

---

## 🛒 Phase 6: Cart & Order System
- [ ] Step 6.1 — Design `Order` entity (user, bus, stop, status, total)
- [ ] Step 6.2 — Design `OrderItem` entity (order, menuItem, qty, price)
- [ ] Step 6.3 — Create repositories
- [ ] Step 6.4 — Create `OrderService` (place order, calculate total)
- [ ] Step 6.5 — Create `OrderController` (POST /orders, GET /orders/{id})
- [ ] Step 6.6 — Create order request/response DTOs
- [ ] Step 6.7 — Implement order validation (stop is upcoming, restaurant open)
- [ ] Step 6.8 — Test order placement API

---

## 💳 Phase 7: Payment Integration
- [ ] Step 7.1 — Create `Payment` entity (order, amount, status, txnId)
- [ ] Step 7.2 — Create `PaymentService` (mock gateway flow)
- [ ] Step 7.3 — Create `PaymentController` (initiate + confirm endpoints)
- [ ] Step 7.4 — Update order status after payment success
- [ ] Step 7.5 — Test payment flow end-to-end

---

## 📦 Phase 8: Order Tracking & Status Lifecycle
- [ ] Step 8.1 — Define `OrderStatus` enum (PLACED → CONFIRMED → PREPARING → AGENT_ASSIGNED → DELIVERED)
- [ ] Step 8.2 — Create status update service method
- [ ] Step 8.3 — Create admin/system endpoint to advance order status
- [ ] Step 8.4 — Broadcast status change via WebSocket to user
- [ ] Step 8.5 — Test full lifecycle

---

## 🚴 Phase 9: Delivery Coordination
- [ ] Step 9.1 — Create `DeliveryAgent` entity (name, phone, available)
- [ ] Step 9.2 — Create `DeliveryTask` entity (agent, order, assignedAt, status)
- [ ] Step 9.3 — Create `DeliveryService` (assign agent, notify with bus ETA)
- [ ] Step 9.4 — Create `DeliveryController` (agent endpoints)
- [ ] Step 9.5 — Test agent assignment + notification

---

## ⚠️ Phase 10: Exception Handling & Validation
- [ ] Step 10.1 — Create `GlobalExceptionHandler` (@ControllerAdvice)
- [ ] Step 10.2 — Create custom exceptions (ResourceNotFoundException, etc.)
- [ ] Step 10.3 — Add `@Valid` bean validation to all DTOs
- [ ] Step 10.4 — Create consistent `ApiResponse<T>` wrapper

---

## 🌐 Phase 11: Frontend — Next.js
- [ ] Step 11.1 — Create Next.js project, understand folder structure
- [ ] Step 11.2 — Set up Axios, Zustand store (auth + cart)
- [ ] Step 11.3 — Build Login / Register pages
- [ ] Step 11.4 — Build Home page (bus search form)
- [ ] Step 11.5 — Build Bus Tracking page (Leaflet map + WebSocket)
- [ ] Step 11.6 — Build Stop → Restaurants listing page
- [ ] Step 11.7 — Build Restaurant menu + Cart page
- [ ] Step 11.8 — Build Checkout + Payment page
- [ ] Step 11.9 — Build Order Tracking page (live status)

---

## 📋 Phase 12: Final Review
- [ ] Step 12.1 — End-to-end flow test (search → order → delivered)
- [ ] Step 12.2 — Write README with setup instructions
