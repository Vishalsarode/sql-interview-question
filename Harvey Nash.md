📦 Delivery & eCommerce Application – SQL Schema
1️⃣ Users (Customers / Retailers)
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(150),
    phone VARCHAR(20),
    user_type VARCHAR(20), -- CUSTOMER / MERCHANT / ADMIN
    created_at TIMESTAMP
);

2️⃣ Merchants (Retailers using the platform)
CREATE TABLE merchants (
    merchant_id INT PRIMARY KEY,
    merchant_name VARCHAR(150),
    contact_email VARCHAR(150),
    is_active BOOLEAN,
    created_at TIMESTAMP
);

3️⃣ Products
CREATE TABLE products (
    product_id INT PRIMARY KEY,
    merchant_id INT,
    product_name VARCHAR(150),
    category VARCHAR(100),
    price DECIMAL(10,2),
    is_active BOOLEAN,
    FOREIGN KEY (merchant_id) REFERENCES merchants(merchant_id)
);

4️⃣ Orders (CORE table – very important)
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    user_id INT,
    merchant_id INT,
    order_status VARCHAR(30), 
    -- CREATED, CONFIRMED, SHIPPED, DELIVERED, CANCELLED
    order_total DECIMAL(10,2),
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    FOREIGN KEY (merchant_id) REFERENCES merchants(merchant_id)
);

5️⃣ Order Items
CREATE TABLE order_items (
    order_item_id INT PRIMARY KEY,
    order_id INT,
    product_id INT,
    quantity INT,
    item_price DECIMAL(10,2),
    FOREIGN KEY (order_id) REFERENCES orders(order_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);

6️⃣ Deliveries (Tracked / Click & Collect / Lockers)
CREATE TABLE deliveries (
    delivery_id INT PRIMARY KEY,
    order_id INT,
    delivery_type VARCHAR(50), 
    -- HOME_DELIVERY / CLICK_COLLECT / LOCKER
    delivery_status VARCHAR(30), 
    -- PENDING, IN_TRANSIT, DELIVERED, FAILED
    courier_name VARCHAR(100),
    tracking_number VARCHAR(100),
    expected_delivery_date DATE,
    actual_delivery_date DATE,
    FOREIGN KEY (order_id) REFERENCES orders(order_id)
);

7️⃣ Tracking Events (very common in interviews)
CREATE TABLE tracking_events (
    event_id INT PRIMARY KEY,
    delivery_id INT,
    event_status VARCHAR(50),
    event_time TIMESTAMP,
    location VARCHAR(150),
    FOREIGN KEY (delivery_id) REFERENCES deliveries(delivery_id)
);

8️⃣ Application Incidents (Support tickets)
CREATE TABLE incidents (
    incident_id INT PRIMARY KEY,
    order_id INT,
    severity VARCHAR(10), 
    -- SEV1, SEV2, SEV3
    incident_status VARCHAR(30), 
    -- OPEN, IN_PROGRESS, RESOLVED
    reported_by VARCHAR(50), -- CUSTOMER / SYSTEM / MERCHANT
    created_at TIMESTAMP,
    resolved_at TIMESTAMP,
    FOREIGN KEY (order_id) REFERENCES orders(order_id)
);

9️⃣ Incident Logs (Support engineer work)
CREATE TABLE incident_logs (
    log_id INT PRIMARY KEY,
    incident_id INT,
    log_message TEXT,
    logged_by VARCHAR(100),
    logged_at TIMESTAMP,
    FOREIGN KEY (incident_id) REFERENCES incidents(incident_id)
);

🔟 SLA Tracking
CREATE TABLE sla_tracking (
    sla_id INT PRIMARY KEY,
    incident_id INT,
    sla_minutes INT,
    breached BOOLEAN,
    FOREIGN KEY (incident_id) REFERENCES incidents(incident_id)
);

🎯 Why this schema is IMPORTANT for you

With this schema, you can practice real interview questions, such as:

Orders stuck in SHIPPED but not delivered

Deliveries without tracking events

SEV-1 incidents breaching SLA

Merchants with high failure rates

Customers impacted by delivery delays

Exactly what Application Support Engineers do.

🔥 Next step (recommended)

I strongly suggest we now do:

1️⃣ 10 SQL interview questions on this schema
2️⃣ SEV-1 production issue debugging using SQL
3️⃣ UK-style interview SQL speed test (2–3 min queries)

Tell me what you want next, and I’ll build it on this same schema 💪

give me sql questions 

Perfect. Below are REAL Application Support / Production Support SQL questions based exactly on the schema I gave you.
These are the kinds of questions UK product companies actually test — not academic stuff.

🔵 BASIC SUPPORT QUERIES (Speed & Accuracy)
Q1. List all orders created in the last 24 hours.
SELECT *
FROM orders
WHERE created_at >= NOW() - INTERVAL '1 DAY';

Q2. Find all orders with status CANCELLED.
SELECT order_id, user_id, order_total
FROM orders
WHERE order_status = 'CANCELLED';

Q3. Count total orders per merchant.
SELECT merchant_id, COUNT(*) AS total_orders
FROM orders
GROUP BY merchant_id;

Q4. List deliveries that are still IN_TRANSIT.
SELECT delivery_id, order_id, courier_name
FROM deliveries
WHERE delivery_status = 'IN_TRANSIT';

Q5. Find deliveries without a tracking number.
SELECT delivery_id, order_id
FROM deliveries
WHERE tracking_number IS NULL;

🟡 INTERMEDIATE APPLICATION SUPPORT QUERIES
Q6. Orders that are SHIPPED but not yet delivered.
SELECT o.order_id, o.order_status, d.delivery_status
FROM orders o
JOIN deliveries d ON o.order_id = d.order_id
WHERE o.order_status = 'SHIPPED'
  AND d.delivery_status <> 'DELIVERED';

Q7. Find deliveries that missed expected delivery date.
SELECT delivery_id, order_id, expected_delivery_date, actual_delivery_date
FROM deliveries
WHERE actual_delivery_date IS NULL
  AND expected_delivery_date < CURRENT_DATE;

Q8. Customers who placed more than 3 orders.
SELECT user_id, COUNT(*) AS order_count
FROM orders
GROUP BY user_id
HAVING COUNT(*) > 3;

Q9. Merchants with cancelled orders.
SELECT DISTINCT m.merchant_id, m.merchant_name
FROM merchants m
JOIN orders o ON m.merchant_id = o.merchant_id
WHERE o.order_status = 'CANCELLED';

Q10. Orders that have no delivery record.
SELECT o.order_id
FROM orders o
LEFT JOIN deliveries d ON o.order_id = d.order_id
WHERE d.delivery_id IS NULL;

🔴 ADVANCED / PRODUCTION ISSUE QUERIES (Very Important)
Q11. SEV-1 incidents that breached SLA.
SELECT i.incident_id, s.sla_minutes
FROM incidents i
JOIN sla_tracking s ON i.incident_id = s.incident_id
WHERE i.severity = 'SEV1'
  AND s.breached = TRUE;

Q12. Open incidents older than 4 hours.
SELECT incident_id, created_at
FROM incidents
WHERE incident_status = 'OPEN'
  AND created_at < NOW() - INTERVAL '4 HOURS';

Q13. Deliveries with no tracking events.
SELECT d.delivery_id, d.order_id
FROM deliveries d
LEFT JOIN tracking_events t ON d.delivery_id = t.delivery_id
WHERE t.event_id IS NULL;

Q14. Orders impacted by delivery failures.
SELECT DISTINCT o.order_id
FROM orders o
JOIN deliveries d ON o.order_id = d.order_id
WHERE d.delivery_status = 'FAILED';

Q15. Identify merchants with highest delivery failures.
SELECT o.merchant_id, COUNT(*) AS failed_deliveries
FROM orders o
JOIN deliveries d ON o.order_id = d.order_id
WHERE d.delivery_status = 'FAILED'
GROUP BY o.merchant_id
ORDER BY failed_deliveries DESC;

🧠 INCIDENT DEBUGGING (Interview Favourite)
Q16. Full issue trace for a failed order.
SELECT o.order_id,
       o.order_status,
       d.delivery_status,
       i.incident_status,
       i.severity
FROM orders o
LEFT JOIN deliveries d ON o.order_id = d.order_id
LEFT JOIN incidents i ON o.order_id = i.order_id
WHERE o.order_id = 101;

Q17. Incidents without any logs added.
SELECT i.incident_id
FROM incidents i
LEFT JOIN incident_logs l ON i.incident_id = l.incident_id
WHERE l.log_id IS NULL;

Q18. Average resolution time per severity.
SELECT severity,
       AVG(EXTRACT(EPOCH FROM (resolved_at - created_at))/60) AS avg_minutes
FROM incidents
WHERE resolved_at IS NOT NULL
GROUP BY severity;

🟣 UK INTERVIEW “THINKING” QUESTIONS
Q19. Orders delayed more than 2 days.
SELECT o.order_id, d.expected_delivery_date
FROM orders o
JOIN deliveries d ON o.order_id = d.order_id
WHERE d.actual_delivery_date IS NULL
  AND CURRENT_DATE - d.expected_delivery_date > 2;

Q20. Find repeat incidents for the same merchant.
SELECT o.merchant_id, COUNT(i.incident_id) AS incident_count
FROM incidents i
JOIN orders o ON i.order_id = o.order_id
GROUP BY o.merchant_id
HAVING COUNT(i.incident_id) > 5;
