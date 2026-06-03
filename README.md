-- Create Database
CREATE DATABASE Ecommerce_SQL_Database;
USE Ecommerce_SQL_Database;

-- Create Customers Table
CREATE TABLE Customers (
    customer_id INT PRIMARY KEY,
    customer_name VARCHAR(50),
    city VARCHAR(50)
);

-- Create Products Table
CREATE TABLE Products (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(50),
    category VARCHAR(50),
    price DECIMAL(10,2)
);

-- Create Orders Table
CREATE TABLE Orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    product_id INT,
    quantity INT,
    order_date DATE,
    FOREIGN KEY (customer_id) REFERENCES Customers(customer_id),
    FOREIGN KEY (product_id) REFERENCES Products(product_id)
);

-- Insert Customers
INSERT INTO Customers VALUES
(1,'Amit','Delhi'),
(2,'Sneha','Mumbai'),
(3,'Raj','Bangalore'),
(4,'Pooja','Chennai'),
(5,'Vikram','Hyderabad');

-- Insert Products
INSERT INTO Products VALUES
(101,'Laptop','Electronics',50000),
(102,'Mobile','Electronics',20000),
(103,'Shoes','Fashion',3000),
(104,'Watch','Accessories',5000),
(105,'Headphones','Electronics',2500);

-- Insert Orders
INSERT INTO Orders VALUES
(1001,1,101,1,'2025-01-10'),
(1002,2,102,2,'2025-01-15'),
(1003,3,103,3,'2025-02-01'),
(1004,1,104,2,'2025-02-10'),
(1005,4,105,4,'2025-03-05'),
(1006,5,101,1,'2025-03-20');


-- 1. SELECT

SELECT * FROM Customers;


-- 2. WHERE

SELECT * FROM Products
WHERE price > 5000;


-- 3. ORDER BY

SELECT * FROM Products
ORDER BY price DESC;


-- 4. GROUP BY with SUM

SELECT customer_id,
       SUM(quantity) AS total_items
FROM Orders
GROUP BY customer_id;


-- 5. INNER JOIN

SELECT c.customer_name,
       p.product_name,
       o.quantity
FROM Orders o
INNER JOIN Customers c
ON o.customer_id = c.customer_id
INNER JOIN Products p
ON o.product_id = p.product_id;


-- 6. LEFT JOIN

SELECT c.customer_name,
       o.order_id
FROM Customers c
LEFT JOIN Orders o
ON c.customer_id = o.customer_id;


-- 7. RIGHT JOIN (MySQL/PostgreSQL)

SELECT c.customer_name,
       o.order_id
FROM Customers c
RIGHT JOIN Orders o
ON c.customer_id = o.customer_id;


-- 8. Aggregate Functions

SELECT
COUNT(*) AS total_orders,
SUM(quantity) AS total_quantity,
AVG(quantity) AS average_quantity
FROM Orders;


-- 9. Subquery
      
SELECT product_name, price
FROM Products
WHERE price >
(
SELECT AVG(price)
FROM Products
);


-- 10. Average Revenue Per Customer

SELECT customer_id,
AVG(quantity * p.price) AS avg_revenue
FROM Orders o
JOIN Products p
ON o.product_id = p.product_id
GROUP BY customer_id;


-- 11. Create View

CREATE VIEW Customer_Sales AS
SELECT c.customer_name,
       p.product_name,
       o.quantity,
       (o.quantity * p.price) AS total_amount
FROM Orders o
JOIN Customers c
ON o.customer_id = c.customer_id
JOIN Products p
ON o.product_id = p.product_id;

SELECT * FROM Customer_Sales;


-- 12. Create Index

CREATE INDEX idx_customer
ON Orders(customer_id);


-- 13. HAVING Clause

SELECT customer_id,
SUM(quantity) AS total_qty
FROM Orders
GROUP BY customer_id
HAVING SUM(quantity) > 2;
