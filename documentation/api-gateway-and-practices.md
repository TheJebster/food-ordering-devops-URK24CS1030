# API Gateway and Microservices Best Practices

## What Does an API Gateway Do?
An **API Gateway** acts as a single entry point between client applications (such as web browsers and mobile apps) and multiple backend microservices. Instead of clients communicating directly with each individual service, all requests pass through the API Gateway.

### Key Responsibilities
- **Single Entry Point:** Provides one unified access point for clients, simplifying client-side integration.
- **Request Routing:** Directs incoming requests to the appropriate microservice based on the request path or operation.
- **Authentication:** Verifies user identity and enforces access control before forwarding requests.
- **Rate Limiting:** Controls the number of incoming requests to protect backend services from overload.
- **Request Management:** Validates incoming requests and can combine responses from multiple services.

### Routing Example
When a customer interacts with the Online Food Ordering System through the API Gateway:
- **Login request** → routed to the **User Service**
- **Restaurant search** → routed to the **Restaurant Service**
- **Food selection** → routed to the **Menu Service**
- **Place Order request** → routed to the **Order Service**
- **Payment request** → routed to the **Payment Service**

---

## Five Microservices Best Practices
1. **Single Responsibility:** Each microservice should focus on one specific business capability (e.g., Order Service handles orders, Payment Service handles payments) so it remains small, clear, and maintainable.
2. **Loose Coupling:** Services should communicate through well-defined APIs without depending on each other's internal implementation or database, allowing changes in one service without breaking others.
3. **Independent Deployment:** Each service should have its own build and deployment pipeline so teams can release updates to a single service without redeploying the entire application.
4. **Fault Isolation:** Failures in one microservice should be contained (using timeouts, retries, or fallbacks) so that an issue in a non-critical service such as Notification Service does not bring down order placement.
5. **Independent Scaling:** High-traffic services (such as the Order Service during peak lunch or dinner hours) should be scaled independently without scaling the rest of the platform.
