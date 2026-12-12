# API Gateway and Microservices Best Practices

**Project:** Online Food Ordering System

## What Does an API Gateway Do?
An API Gateway acts as a single entry point between client applications (Customer / Mobile App, Restaurant Portal, Delivery Partner App) and the backend microservices of the Online Food Ordering System.

### Key Responsibilities
- **Provides one entry point for clients:** Gives all client applications a single centralized endpoint instead of requiring them to know the addresses of individual microservices.
- **Routes requests to the appropriate service:** Inspects each incoming API call and forwards it to the responsible microservice:
  - Login / account requests → **User Service**
  - Restaurant search / browsing → **Restaurant Service**
  - Food menu selection → **Menu Service**
  - Shopping cart actions → **Cart Service**
  - Order placement → **Order Service**
  - Online payment processing → **Payment Service**
  - Delivery assignment and status updates → **Delivery Service**
  - Order and delivery alerts → **Notification Service**
- **Can support authentication and rate limiting:** Verifies user identity (such as tokens/sessions) before forwarding requests and limits incoming request rates to protect backend services from overload or abuse.
- **Request management:** Validates incoming requests and can aggregate responses from multiple services when needed.

**Example:** When a customer submits a **Place Order** request from the mobile app, the API Gateway verifies authentication and routes the request to the **Order Service**.

---

## Five Microservices Best Practices

1. **Single responsibility**
   Each microservice owns one well-defined business capability (for example, the `Order Service` manages orders, the `Payment Service` handles payments, and the `Delivery Service` manages deliveries), keeping services focused and easy to maintain.

2. **Loose coupling**
   Services interact through well-defined APIs or asynchronous events without sharing internal code or database schemas directly, allowing one service to evolve without breaking others.

3. **Independent deployment**
   Individual services can be built, tested, and deployed separately. Updating the `Payment Service` or `Menu Service` does not require redeploying the entire Online Food Ordering System.

4. **Fault isolation**
   Errors inside one service are contained so they do not bring down the entire platform. For example, a failure in the `Notification Service` does not stop customers from browsing menus or placing orders.

5. **Independent scaling**
   Only the services experiencing higher load need to be scaled out. During peak lunch or dinner hours, the `Order Service` and `Menu Service` can be scaled independently without scaling every other component.
