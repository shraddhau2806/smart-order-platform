# Order Service - Low Level Design

## 1. Responsibilities

The Order Service is responsible for:
- Creating orders
- Managing order lifecycle
- Publishing Kafka events
- Updating order status

It is NOT responsible for:
- Payment processing
- Inventory management
- Notifications

---

## 2. Package Structure

```text
com.smartorder.orderservice
│
├── controller
├── service
├── service/impl
├── repository
├── entity
├── dto
├── kafka
├── kafka/producer
├── kafka/consumer
├── exception
├── mapper
├── enums
└── config
```

---

## 3. Entity Design

### Order Entity

```java
@Entity
@Table(name = "orders")
public class Order {

    @Id
    private String orderId;

    private String userId;

    @Enumerated(EnumType.STRING)
    private OrderStatus status;

    private BigDecimal totalAmount;

    private LocalDateTime createdAt;
}
```

---

### OrderStatus Enum

```java
public enum OrderStatus {
    PENDING,
    COMPLETED,
    FAILED
}
```

---

## 4. APIs

### Create Order

```http
POST /orders
```

Request:

```json
{
  "userId": "USER1",
  "items": [
    {
      "productId": "P1",
      "quantity": 2,
      "price": 100
    }
  ]
}
```

Response:

```json
{
  "orderId": "ORD1001",
  "status": "PENDING"
}
```

---

### Get Order

```http
GET /orders/{orderId}
```

---

## 5. Kafka Integration

### Producer Topics
- order-created

### Consumer Topics
- payment-success
- payment-failed
- inventory-reserved
- inventory-failed

---

## 6. Database Schema

### orders

| Column | Type |
|---|---|
| order_id | varchar |
| user_id | varchar |
| status | varchar |
| total_amount | decimal |
| created_at | timestamp |

---

### order_items

| Column | Type |
|---|---|
| item_id | varchar |
| order_id | varchar |
| product_id | varchar |
| quantity | int |
| price | decimal |

---

## 7. Design Decisions

### Why Kafka?
- Loose coupling
- Async processing
- Scalability

### Why PostgreSQL?
- Strong consistency
- ACID transactions

### Why Separate OrderItem Table?
- Supports multiple items per order
- Normalized relational design
