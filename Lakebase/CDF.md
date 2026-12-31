# Change Data Feed (CDF) with Lakebase Postgres

*Curated by [Tajamul Khan](https://github.com/tajamulkhann) (`@TajamulCodes`)*

### 1. Create the Operational Table
Run in your Lakebase SQL Editor:
```sql
CREATE TABLE customer_orders (
    order_id      INTEGER NOT NULL PRIMARY KEY,
    customer_name TEXT    NOT NULL,
    product       TEXT    NOT NULL,
    amount        BIGINT  NOT NULL,
    status        TEXT    NOT NULL
);
```

### 2. Insert Initial Records
```sql
INSERT INTO customer_orders (order_id, customer_name, product, amount, status)
VALUES
    (1001, 'Aarav',  'Laptop',     1200, 'PLACED'),
    (1002, 'Meera',  'Headphones',  200, 'PLACED'),
    (1003, 'Rohan',  'Monitor',     450, 'PLACED');
```

### 3. Enable Full Row Change Tracking
```sql
ALTER TABLE customer_orders
REPLICA IDENTITY FULL;
```

### 4. Test Live `INSERT` & `UPDATE` Capture
```sql
INSERT INTO customer_orders (order_id, customer_name, product, amount, status)
VALUES (1004, 'Ananya', 'Mechanical Keyboard', 150, 'PLACED');

UPDATE customer_orders
SET status = 'SHIPPED'
WHERE order_id = 1004;
```
