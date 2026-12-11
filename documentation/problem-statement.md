# Food Delivery App

## Project Name
Food Delivery App

## Problem Statement
Local customers often struggle to discover which nearby restaurants offer specific dishes and lack a unified way to order food with transparent delivery timelines. At the same time, restaurant managers need a streamlined platform to manage their menus and orders, while delivery partners require efficient location-based dispatch to minimize transit times. Furthermore, multi-party food delivery marketplaces face trust and reconciliation challenges when handling payments between customers and restaurants. The Food Delivery App solves these issues by providing a centralized platform with dish-level restaurant search, location-based delivery partner assignment with live ETA tracking, and a super-admin-mediated payment and settlement workflow.

## Target Users
1. **Customer:** Searches for food items and restaurants, places orders, pays through the payment portal, tracks order status and ETA, and views order history/reviews.
2. **Restaurant (Restaurant Manager / Owner):** Manages restaurant profiles, food menus, pricing, and item availability, accepts incoming orders, and receives payouts from the Super Admin.
3. **Delivery Partner (Delivery Person):** Receives location-based delivery assignments, updates pickup and delivery statuses, and navigates between restaurants and customers.
4. **Administrator (Super Admin):** Oversees the entire platform, manages users and restaurants, monitors orders and deliveries, and handles the two-stage payment portal (collecting payments from customers and settling funds to restaurant owners).

## Eight Application Features
1. **User Authentication & Role-Based Access Control:** Secure registration and login with dedicated dashboards and permissions for Customers, Restaurant Managers, Delivery Partners, and the Super Admin.
2. **Food Search & Restaurant Discovery:** Allows customers to search for specific food items and dynamically lists all restaurants that serve them, along with menus and availability.
3. **Restaurant & Menu Management:** Enables restaurant managers to create, update, and remove menu items, prices, and availability in real time.
4. **Order Placement & Checkout:** Lets customers add items to a cart, review order summaries, and place orders seamlessly.
5. **Admin-Mediated Payment Portal & Settlement:** Processes customer payments into the Super Admin's portal first and enables the Super Admin to settle payouts to restaurant owners.
6. **Location-Based Delivery Partner Assignment:** Automatically matches and assigns available delivery partners based on proximity to the restaurant and delivery location.
7. **Real-Time Order Status & ETA Tracking:** Displays an estimated time of arrival (ETA) immediately after ordering and provides live status updates through preparation, pickup, and delivery.
8. **Ratings, Reviews & Order History:** Maintains past order records for users and allows customers to rate and review restaurants and delivery experiences.

## Technology Stack (Frontend, Backend & Database)
- **Frontend:** React (single-page web application with responsive, role-based interfaces for customers, restaurant managers, delivery partners, and the super admin).
- **Backend:** Node.js with Express.js (RESTful API handling authentication, food/restaurant search, order lifecycle, location-based delivery assignment, ETA calculation, and two-stage payment orchestration).
- **Database:** PostgreSQL (relational database storing users, roles, restaurants, menu items, orders, delivery assignments, location coordinates, payment transactions, and reviews).
