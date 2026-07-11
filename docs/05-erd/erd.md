# ERD (데이터베이스 설계)

## 개정 이력

| 버전 | 일자 | 작성자 | 변경 내용 |
|------|------|--------|-----------|
| 0.1  | 2026-07-11 | (작성자명) | 최초 작성 |

## 엔티티 관계도

```mermaid
erDiagram
    MEMBER ||--o{ ORDER_ : "주문한다"
    ORDER_ ||--|{ ORDER_ITEM : "포함한다"
    PRODUCT ||--o{ ORDER_ITEM : "포함된다"
    ORDER_ ||--|| PAYMENT : "결제된다"

    MEMBER {
        string member_id PK
        string email
        string password
        datetime created_at
    }
    ORDER_ {
        string order_id PK
        string member_id FK
        datetime order_date
        string status
    }
    ORDER_ITEM {
        string order_item_id PK
        string order_id FK
        string product_id FK
        int quantity
        int price
    }
    PRODUCT {
        string product_id PK
        string name
        int price
        int stock
    }
    PAYMENT {
        string payment_id PK
        string order_id FK
        int amount
        string status
    }
