# API Gateway and Microservices Best Practices

**Project:** Online Food Ordering System

## What Does an API Gateway Do?
An API Gateway acts as a single entry point between client applications (Customer Web/Mobile App, Restaurant Dashboard, Delivery Partner App) and the backend microservices.

### Key Responsibilities
- **Provides one entry point for clients:** Clients communicate with a single unified endpoint instead of tracking individual microservice URLs and ports.
- **Routes requests to the appropriate service:** Directs incoming API requests to the responsible backend microservice:
  - Login / profile requests → **User Service**
  - Browse / search restaurants → **Restaurant Service**
  - View menu items and prices → **Menu Service**
  - Cart updates → **Cart Service**
  - Place Order request → **Order Service**
  - Online payment → **Payment Service**
  - Delivery tracking updates → **Delivery Service**
- **Supports authentication and rate limiting:** Verifies user identity (e.g., JWT/token validation) before forwarding requests and controls incoming request rates to protect backend services from abuse or traffic spikes.
- **Request management:** Can validate incoming payloads and aggregate responses from multiple services when needed.

**Example:** When a customer submits a **Place Order** request, the API Gateway authenticates the user and routes the request directly to the **Order Service**.

---

## Five Microservices Best Practices

1. **Single Responsibility**
   Each microservice focuses on one specific business capability (e.g., `Order Service` handles orders, `Payment Service` handles transactions, `Delivery Service` handles delivery assignments), keeping services small, clear, and maintainable.

2. **Loose Coupling**
   Services communicate through well-defined APIs or events without depending on each other's internal implementation or database schema, so changes in one service do not break others.

3. **Independent Deployment**
   Each service can be built, tested, and deployed on its own schedule. Updating the `Payment Service` does not require redeploying the `Menu Service` or the entire platform.

4. **Fault Isolation**
   A failure in one non-critical service (such as the `Notification Service`) is contained and does not bring down core features like browsing menus or placing orders.

5. **Independent Scaling**
   Individual services can be scaled based on demand. During peak lunch or dinner hours, the `Order Service` and `Menu Service` can be scaled up without scaling less-loaded services.
