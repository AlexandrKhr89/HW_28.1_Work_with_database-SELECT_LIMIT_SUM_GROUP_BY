
### 1. Створення бази даних з назвою `sales_database`.

```postgresql
postgres=# create user userhw28 with password 'pass';
CREATE ROLE
postgres=# create database sales_database with owner userhw28;
CREATE DATABASE
\q
psql -h localhost -d sales_database -U userhw28
```
 
### 2. Створення таблиці з назвою `sales` у базі даних `sales_database`, яка буде містити наступні поля та обмеження:

    - id (цілочисельний тип, автоінкрементний, первинний ключ),
    - product (рядковий тип, назва продукту),
    - price (числовий тип, ціна продукту),
    - quantity (цілочисельний тип, кількість продуктів).

```postgresql
create table sales(
id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY
, product VARCHAR(254)
, price numeric(10,2)
, CONSTRAINT price_must_be_positive 
CHECK (price > 0)
, quantity INT
, CONSTRAINT quantity_must_be_positive 
CHECK (quantity > 0));
```
#### Result
```postgresql
CREATE TABLE
sales_database=> \dt
          List of tables
 Schema | Name  | Type  |  Owner
--------+-------+-------+----------
 public | sales | table | userhw28
(1 row)
```

### 3. Вставка даних:

```postgresql
insert into sales (product, price, quantity) values
  ('Laptop', 1000, 5)
, ('Phone', 700, 3)
, ('Tablet', 500, 2)
, ('Printer', 300, 4)
, ('Laptop', 1000, 5)
, ('Phone', 700, 3)
, ('Tablet', 500, 2)
, ('Printer', 300, 4)
, ('Laptop', 2000, 5)
, ('Phone', 800, 6)
, ('Printer', 500, 4);
```
```postgresql
INSERT 0 11
```
### 4. Вибірка всих записів з таблиці sales

```postgresql
select * from sales;
```
#### Result
```postgresql
 id | product |  price  | quantity
----+---------+---------+----------
  1 | Laptop  | 1000.00 |        5
  2 | Phone   |  700.00 |        3
  3 | Tablet  |  500.00 |        2
  4 | Printer |  300.00 |        4
  5 | Laptop  | 1000.00 |        5
  6 | Phone   |  700.00 |        3
  7 | Tablet  |  500.00 |        2
  8 | Printer |  300.00 |        4
  9 | Laptop  | 2000.00 |        5
 10 | Phone   |  800.00 |        6
 11 | Printer |  500.00 |        4
(11 rows)
```
### 5. Вибірка з обмеженням (LIMIT) перших двох записів з таблиці sales 

```postgresql
select * from sales limit 2;
```
#### Result
```postgresql
 id | product |  price  | quantity
----+---------+---------+----------
  1 | Laptop  | 1000.00 |        5
  2 | Phone   |  700.00 |        3
(2 rows)
```
### 6. Обчислення суми (SUM) загальної вартісті всіх продуктів у таблиці sales

```postgresql
select sum(price * quantity) from sales;
```
#### Result
```postgresql
   sum
----------
 35400.00
(1 row)
```
### 7. Групування даних (GROUP BY) у таблиці sales за назвою продукту (product), обчислення загальної кількісті продуктів кожного типу та середньої ціни за одиницю продукту.

```postgresql
select product
, sum(quantity) as product_quantity
, round(sum(price::numeric * quantity) / sum (quantity), 2) as avg_price
from sales 
group by product
order by product;
```
#### Result
```postgresql
 product | product_quantity | avg_price
---------+------------------+-----------
 Laptop  |               15 |   1333.33
 Phone   |               12 |    750.00
 Printer |               12 |    366.67
 Tablet  |                4 |    500.00
(4 rows)

```

![[1.png]]
![[2.png]]
