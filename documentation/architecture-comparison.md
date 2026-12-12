# Architecture Comparison: Monolithic vs. Microservices

## Comparison Table

| Criteria | Monolithic | Microservices |
| :--- | :--- | :--- |
| **Structure** | One integrated application | Independent services |
| **Deployment** | Deploy the application as one unit | Services can be deployed independently |
| **Scaling** | Often scale the application as a whole | Scale selected services |
| **Fault isolation** | A failure may affect more of the application | Can isolate failures when designed well |
| **Development complexity** | Often simpler to start | More distributed-system complexity |
| **Technology flexibility** | Usually more uniform | Services can use different technologies |

## Architecture Recommendation
For the **Online Food Ordering System**, I would choose a **microservices architecture** because core workflows like order placement, payments, and live delivery tracking experience uneven peak loads (such as lunch and dinner rushes) and benefit from independent scaling and deployment. Isolating faults per service also ensures that an issue in a secondary component like notifications does not disrupt customers from browsing menus or placing orders. While it introduces more distributed-system complexity than a monolith, an API Gateway keeps client communication simple and prepares the platform for long-term growth.
