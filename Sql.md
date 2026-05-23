# 1. WHERE vs HAVING

### Difference

| WHERE                                  | HAVING                            |
| -------------------------------------- | --------------------------------- |
| Rows ko filter karta hai               | Groups ko filter karta hai        |
| GROUP BY se pehle use hota hai         | GROUP BY ke baad use hota hai     |
| Aggregate functions use nahi kar sakte | Aggregate functions use kar sakte |

### Example

```sql
SELECT * FROM employees
WHERE salary > 50000;
```

```sql
SELECT department, COUNT(*)
FROM employees
GROUP BY department
HAVING COUNT(*) > 5;
```

### Hindi Explanation

WHERE individual rows check karta hai.
HAVING grouped data check karta hai.

### Trick to Remember

👉 **W**HERE = **W**orks before grouping
👉 **H**AVING = **H**appens after grouping

---

# 2. How to Find Duplicates in a Table

### Query

```sql
SELECT name, COUNT(*)
FROM employees
GROUP BY name
HAVING COUNT(*) > 1;
```

### Hindi Explanation

GROUP BY same values ko group karta hai aur COUNT duplicate values count karta hai.

### Trick

👉 Duplicate = GROUP BY + HAVING COUNT > 1

---

# 3. INNER JOIN vs LEFT JOIN

| INNER JOIN               | LEFT JOIN                         |
| ------------------------ | --------------------------------- |
| Sirf matching records    | Left table ke saare records       |
| Non matching rows remove | Non matching rows bhi dikhte hain |

### Example

```sql
SELECT *
FROM A
INNER JOIN B
ON A.id = B.id;
```

```sql
SELECT *
FROM A
LEFT JOIN B
ON A.id = B.id;
```

### Hindi Explanation

INNER JOIN dono tables ka common data laata hai.
LEFT JOIN left table ka pura data laata hai.

### Trick

👉 INNER = Intersection
👉 LEFT = Left sab ayega

---

# 4. UNION vs UNION ALL

| UNION                      | UNION ALL                |
| -------------------------- | ------------------------ |
| Duplicate remove karta hai | Duplicate bhi rakhta hai |
| Slow                       | Fast                     |

### Example

```sql
SELECT name FROM A
UNION
SELECT name FROM B;
```

```sql
SELECT name FROM A
UNION ALL
SELECT name FROM B;
```

### Hindi Explanation

UNION unique values deta hai.
UNION ALL sab values deta hai.

### Trick

👉 UNION = Unique
👉 UNION ALL = All records

---

# 5. What are Indexes?

### Answer

Indexes database ki searching fast karte hain.

### Example

Book ke last pages me index hota hai jisse topic jaldi milta hai.

### Hindi Explanation

Indexes data ko quickly locate karne me help karte hain.

### Trick

👉 Index = Shortcut for search

---

# 6. Primary Key vs Foreign Key

| Primary Key       | Foreign Key                |
| ----------------- | -------------------------- |
| Unique identifier | Dusri table ki primary key |
| NULL nahi hota    | NULL ho sakta hai          |
| Ek table me ek    | Multiple ho sakte          |

### Hindi Explanation

Primary key unique identity hoti hai.
Foreign key relationship create karti hai.

### Trick

👉 Primary = Parent
👉 Foreign = Child relation

---

# 7. How GROUP BY Works

### Example

```sql
SELECT department, COUNT(*)
FROM employees
GROUP BY department;
```

### Hindi Explanation

Same department wale records ko ek group me convert karta hai.

### Trick

👉 GROUP BY = Similar data ka group

---

# 8. SELECT Column not in GROUP BY

### Answer

Error aa sakta hai because SQL ko samajh nahi aata kaunsi value select karni hai.

### Example

❌ Wrong

```sql
SELECT department, name
FROM employees
GROUP BY department;
```

### Hindi Explanation

GROUP BY me jo columns nahi hain unko directly select nahi kar sakte unless aggregate function use ho.

### Trick

👉 GROUP BY ke bahar wala column problem create karega

---

# 9. GROUP BY without Aggregate Function

### Example

```sql
SELECT department
FROM employees
GROUP BY department;
```

### Answer

Ye unique departments return karega.

### Hindi Explanation

GROUP BY unique grouping create karega even without COUNT or SUM.

### Trick

👉 GROUP BY alone behaves like DISTINCT

---

# 10. COUNT(*) vs COUNT(column_name)

| COUNT(*)       | COUNT(column)         |
| -------------- | --------------------- |
| All rows count | NULL values ignore    |
| Faster mostly  | Specific column check |

### Example

```sql
SELECT COUNT(*) FROM employees;
```

```sql
SELECT COUNT(email) FROM employees;
```

### Hindi Explanation

COUNT(*) sab rows count karta hai.
COUNT(column) NULL values ko ignore karta hai.

### Trick

👉 * = Everything
👉 Column = Ignore NULL

---

# 11. Subquery vs JOIN

| Subquery             | JOIN                    |
| -------------------- | ----------------------- |
| Query ke andar query | Multiple tables combine |
| Easy for small logic | Faster in large data    |

### Hindi Explanation

Subquery nested query hoti hai.
JOIN tables connect karta hai.

### Trick

👉 Subquery = Query inside query
👉 JOIN = Combine tables

---

# 12. EXISTS vs IN

| EXISTS                | IN                    |
| --------------------- | --------------------- |
| Faster for large data | Better for small data |
| True/False check      | Value matching        |

### Example

```sql
SELECT name
FROM employees e
WHERE EXISTS (
SELECT 1
FROM departments d
WHERE e.dept_id = d.id
);
```

### Hindi Explanation

EXISTS check karta hai record exist karta hai ya nahi.

### Trick

👉 EXISTS = Existence check

---

# 13. Can You Nest Subqueries Multiple Levels Deep?

### Answer

Yes, SQL me multiple nested subqueries possible hain.

### Example

```sql
SELECT *
FROM A
WHERE id IN (
SELECT id
FROM B
WHERE id IN (
SELECT id
FROM C
)
);
```

### Hindi Explanation

Ek query ke andar dusri aur uske andar teesri query likh sakte hain.

### Trick

👉 SQL supports query inside query inside query

---

# 14. Correlated Subquery

### Example

```sql
SELECT name
FROM employees e1
WHERE salary >
(
SELECT AVG(salary)
FROM employees e2
WHERE e1.department = e2.department
);
```

### Hindi Explanation

Outer query ka data inner query use karti hai.

### Trick

👉 Correlated = Connected with outer query

---

# 15. When to Use Subquery Instead of JOIN

### Use Subquery When

1. Complex filtering karna ho
2. Aggregate comparison karna ho
3. Readability better ho

### Hindi Explanation

Jab direct table combine nahi karna ho aur logical filtering karni ho tab subquery useful hoti hai.

### Trick

👉 Filtering logic = Subquery
👉 Combining tables = JOIN
