# Smart Order & Delivery Platform - System Design Document

## 1. Introduction

### Purpose
The purpose of this document is to define the architecture, design decisions, and implementation approach for the Smart Order & Delivery Platform.

This project is designed for:
- Hands-on learning of enterprise backend systems
- Understanding microservices architecture
- Practicing Kafka-based event-driven communication
- Learning system design concepts
- Implementing scalable backend services using Java and Spring Boot

---

## 2. Functional Requirements

### User Features
- Create orders
- View order details
- Track order status
- View order history

### Admin Features
- View all orders
- View payment details
- Monitor inventory
- Access AI insights

---

## 3. Non-Functional Requirements

| Category | Requirement |
|---|---|
| Scalability | Services scale independently |
| Availability | Partial failures should not stop the system |
| Security | JWT authentication |
| Reliability | Retry and DLQ support |
| Consistency | Eventual consistency |

---

## 4. Architecture

```text
                   Angular Frontend
                          |
                    API Gateway
                          |
     -----------------------------------------------------
     |        |          |           |        |          |
   Auth     Order     Payment     Inventory   Notify     AI
               \           |             /
                \----------|------------/
                           |
                        Kafka
```

---

## 5. Microservices

### API Gateway
- JWT validation
- Routing
- Rate limiting

### Auth Service
- User authentication
- JWT token generation

### Order Service
- Order lifecycle management
- Kafka event publishing

### Payment Service
- Payment processing
- Retry handling

### Inventory Service
- Product inventory management
- Stock reservation

### Notification Service
- Email/SMS notifications

### AI Service
- Delay prediction
- Demand analysis

---

## 6. Kafka Topics

| Topic Name | Producer | Consumer |
|---|---|---|
| order-created | Order Service | Payment, Inventory |
| payment-success | Payment Service | Order Service |
| payment-failed | Payment Service | Order Service |
| inventory-reserved | Inventory Service | Order Service |
| inventory-failed | Inventory Service | Order Service |
| order-completed | Order Service | Notification, AI |

---

## 7. Technology Stack

| Layer | Technology |
|---|---|
| Backend | Java 17 |
| Framework | Spring Boot |
| Messaging | Apache Kafka |
| Database | PostgreSQL, MongoDB |
| Frontend | Angular |
| Security | JWT |
| Containerization | Docker |

---

## 8. Conclusion

This project simulates real-world enterprise backend systems using:
- Microservices architecture
- Kafka event-driven workflows
- System design principles
- Scalable backend development
