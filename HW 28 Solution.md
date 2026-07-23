
1. Створення бази даних з назвою `sales_database`.

```postgresql
postgres=# create user userhw28 with password 'pass';
CREATE ROLE
postgres=# create database sales_database with owner userhw28;
CREATE DATABASE
\q
psql -h localhost -d sales_database -U userhw28
```
 
2. Створення таблиці з назвою `sales` у базі даних `sales_database`, яка буде містити наступні поля:

    - id (цілочисельний тип, автоінкрементний, первинний ключ),
    - product (рядковий тип, назва продукту),
    - price (числовий тип, ціна продукту),
    - quantity (цілочисельний тип, кількість продуктів).

```postgresql
sales_database=> create table sales(
sales_database(> id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY
sales_database(> , product VARCHAR(254)
sales_database(> , price money
sales_database(> , quantity INT);
CREATE TABLE
sales_database=> \dt
          List of tables
 Schema | Name  | Type  |  Owner
--------+-------+-------+----------
 public | sales | table | userhw28
(1 row)
```
3. Вставка даних:

    product: "Laptop", price: 1000, quantity: 5
    product: "Phone", price: 700, quantity: 3
    product: "Tablet", price 500, quantity: 2
    product: "Printer", price: 300, quantity: 4

```postgresql
sales_database=> insert into sales (product, price, quantity) values
sales_database-> ('Laptop', 1000, 5)
sales_database-> , ('Phone', 700, 3)
sales_database-> , ('Tablet', 500, 2)
sales_database-> , ('Printer', 300, 4);
INSERT 0 4
sales_database=> select * from sales;
 id | product |   price    | quantity
----+---------+------------+----------
  1 | Laptop  | 1а000,00 ? |        5
  2 | Phone   |   700,00 ? |        3
  3 | Tablet  |   500,00 ? |        2
  4 | Printer |   300,00 ? |        4
(4 rows)

```
1. Вибірка всих записів з таблиці sales
```postgresql
sales_database=> select * from sales;
 id | product |   price    | quantity
----+---------+------------+----------
  1 | Laptop  | 1а000,00 ? |        5
  2 | Phone   |   700,00 ? |        3
  3 | Tablet  |   500,00 ? |        2
  4 | Printer |   300,00 ? |        4
(4 rows)
```
1. Вибірка з обмеженням (LIMIT) перших двох записів з таблиці sales 

```postgresql
sales_database=> select * from sales limit 2;
 id | product |   price    | quantity
----+---------+------------+----------
  1 | Laptop  | 1а000,00 ? |        5
  2 | Phone   |   700,00 ? |        3
(2 rows)
```
1. Обчислення суми (SUM) загальної вартісті всіх продуктів у таблиці sales

```postgresql
sales_database=> select sum(price * quantity) from sales;
    sum
------------
 9а300,00 ?
(1 row)
```
1. Групування даних (GROUP BY) у таблиці sales за назвою продукту (product), обчислення загальної кількісті продуктів кожного типу та середню ціну за одиницю продукту.
```postgresql
sales_database=> select product
sales_database-> , sum(quantity) as product_quantity
sales_database-> , round(AVG(price::numeric), 2) as avg_price
sales_database-> from sales group by product;
 product | product_quantity | avg_price
---------+------------------+-----------
 Printer |                4 |    300.00
 Tablet  |                2 |    500.00
 Phone   |                3 |    700.00
 Laptop  |                5 |   1000.00
(4 rows)

```