day 11/30
---

# 📘 Amazon SQL Interview Question

### ⭐ *Entry-Level Business Analyst – Monthly Average Rating Analysis*

---

## 📝 **Problem Statement**

> Given the `reviews` table, write a query to retrieve the
> **average star rating for each product**, grouped by **month**.
>
> Display:
>
> * Month (numeric)
> * Product ID
> * Average star rating (rounded to 2 decimals)
>
> Sort by **month**, then **product_id**.

---

## 🏗️ **Table Schema**

```sql
CREATE TABLE reviews(
    review_id INT,
    user_id INT,
    submit_date TIMESTAMP,
    product_id INT,
    stars INT
);
```

---

## 📥 **Insert Sample Data**

```sql
INSERT INTO reviews (review_id, user_id, submit_date, product_id, stars) VALUES
(1, 101, '2024-01-02 10:45:00', 501, 5),
(2, 102, '2024-01-03 14:20:00', 501, 4),
(3, 103, '2024-01-05 09:10:00', 502, 3),
(4, 104, '2024-01-07 18:30:00', 503, 5),
(5, 105, '2024-01-10 12:15:00', 504, 2),

(6, 106, '2024-01-12 16:50:00', 502, 1),
(7, 107, '2024-01-15 20:25:00', 503, 4),
(8, 108, '2024-01-18 11:12:00', 505, 5),
(9, 109, '2024-01-21 08:22:00', 506, 3),
(10, 110, '2024-01-23 19:40:00', 504, 4),

(11, 111, '2024-02-01 10:10:00', 501, 5),
(12, 112, '2024-02-03 13:33:00', 507, 2),
(13, 113, '2024-02-05 17:47:00', 508, 4),
(14, 114, '2024-02-07 09:55:00', 503, 5),
(15, 115, '2024-02-10 15:20:00', 502, 3),

(16, 116, '2024-02-13 18:15:00', 506, 1),
(17, 117, '2024-02-14 21:30:00', 508, 4),
(18, 118, '2024-02-18 10:40:00', 505, 5),
(19, 119, '2024-02-20 07:30:00', 507, 2),
(20, 120, '2024-02-22 16:45:00', 504, 4),

(21, 121, '2024-02-25 22:00:00', 503, 5),
(22, 122, '2024-02-26 11:12:00', 506, 3),
(23, 123, '2024-02-27 14:48:00', 501, 4),
(24, 124, '2024-02-28 17:00:00', 502, 2),
(25, 125, '2024-02-29 20:10:00', 505, 5);
```

---

## 🧮 **Solution Query**

```sql
SELECT 
    EXTRACT(MONTH FROM submit_date) AS month,
    product_id,
    ROUND(AVG(stars), 2) AS avg_rating
FROM reviews
GROUP BY 1, 2
ORDER BY 1, 2;
```

---

## 📊 **Final Output**

| ⭐ Month | 📦 Product ID | 🌟 Avg Rating |
| ------: | ------------: | ------------: |
|       1 |           501 |          4.50 |
|       1 |           502 |          2.00 |
|       1 |           503 |          4.50 |
|       1 |           504 |          3.00 |
|       1 |           505 |          5.00 |
|       1 |           506 |          3.00 |
|       2 |           501 |          4.50 |
|       2 |           502 |          2.50 |
|       2 |           503 |          5.00 |

---

