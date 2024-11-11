### Упростите управление данными и запросы. Он содержит всю информацию, связанную с заказами, блюдами, пользователями, ресторанами, клиентами и т. д.

# Структура базы данных
Сущность | Таблица БД | Поле | Смысл поля | Тип данных
-- | -- | -- | -- | --
доставка | delivery | id | Уникальный идентификатор товара | INTEGER
 |    | |data | Дата доставки | DATE
 |    | |address | Адрес доставки | TEXT
 |    | |price | Стоимость доставки | DOUBLE PRECISION
заказать блюдо | order_dish | id | Уникальный идентификатор заказа блюда | INTEGER
 |    | |order_id | Идентификатор заказа | INTEGER
 |    | |dish_id | Идентификатор блюда | INTEGER
 |    | |quantity | Количество блюда | INTEGER
блюдо | |dish | id | Уникальный идентификатор блюда | INTEGER
 |    | |name | Название блюда | VARCHAR(255)
 |    | |cuisine_id | Идентификатор кухни | INTEGER
 |    | |price | Цена блюда | DOUBLE PRECISION
 |    | |quantity | Количество блюда | INTEGER
 |    | |country | Страна заказчика (Беларусь/Китай) | VARCHAR(255)
кухня | |cuisine | id | Уникальный идентификатор кухни | INTEGER
 |    | |name | Название кухни | VARCHAR(255)
токены jwt | jwt_tokens | id | Уникальный идентификатор JWT токена | INTEGER
 |    | |published | Время публикации JWT токена | TIMESTAMP(0)WITHOUT TIME ZONE
 |    | |token | Содержимое JWT токена | TEXT
 |    | |user_id | Идентификатор пользователя | INTEGER
пользователи | users | id | Уникальный идентификатор пользователя | INTEGER
 |    | |login | Логин пользователя | VARCHAR(255)
 |    | |password | Пароль пользователя | VARCHAR(255)
 |    | |role | Роль пользователя | VARCHAR(255) CHECK (“role” IN(‘’))
статус_заказа | order_status | id | Уникальный идентификатор статуса заказа | INTEGER
 |    |name | Название статуса заказа | VARCHAR(255)
ресторан | restaurant | id | Уникальный идентификатор ресторана | INTEGER
 |    | |name | Название ресторана | VARCHAR(255)
 |    | |email | Электронная почта ресторана | VARCHAR(255)
 |    | |phone | Телефон ресторана | VARCHAR(255)
 |    | |address | Уникальный идентификатор заказа | VARCHAR(255)
 |    | |country | Страна покупателя (Беларусь/Китай) | VARCHAR(255)
заказы | orders | id | Уникальный идентификатор заказа | INTEGER
 |    | |customer_id | Идентификатор клиента | INTEGER
 |    | |status_id | Идентификатор статуса заказа | INTEGER
 |    | |delivery_id | Идентификатор доставки | INTEGER
 |    | |total_price | Общая стоимость заказа | DOUBLE PRECISION
 |    | |date | Дата заказа | DATE
клиент | customer | id | Уникальный идентификатор клиента | INTEGER
 |    | |name | Имя клиента | VARCHAR(255)
 |    | |email | Электронная почта клиента | VARCHAR(255)
 |    | |phone | Телефон клиента | VARCHAR(255)
 |    | |state_id | Идентификатор состояния клиента | INTEGER
 |    | |user_id | Идентификатор пользователя | INTEGER

### Диаграмма базы данных

<details>
    <summary>Код диаграммы на языке PlantUML</summary>

```sql
CREATE TABLE delivery(
    id INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    data DATE NOT NULL,
    address TEXT NOT NULL,
    price DOUBLE NOT NULL
);
CREATE TABLE cuisine(
    id INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL
);
CREATE TABLE jwt_tokens(
    id INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    published TIMESTAMP NOT NULL,
    token TEXT NOT NULL,
    user_id INT NOT NULL
);
CREATE TABLE users(
    id INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    login VARCHAR(255) NOT NULL,
    password VARCHAR(255) NOT NULL,
    role VARCHAR(255) NOT NULL
);
ALTER TABLE
    users ADD INDEX users_role_index(role);
CREATE TABLE order_dish(
    id INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    order_id INT NOT NULL,
    dish_id INT NOT NULL,
    quantity INT NOT NULL
);
CREATE TABLE customer(
    id INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL,
    phone VARCHAR(255) NOT NULL,
    state_id INT NOT NULL,
    user_id INT NOT NULL
);
CREATE TABLE dish(
    id INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    cuisine_id INT NOT NULL,
    price DOUBLE NOT NULL,
    quantity INT NOT NULL,
    country VARCHAR(255) NOT NULL
);
CREATE TABLE orders(
    id INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    customer_id INT NOT NULL,
    status_id INT NOT NULL,
    delivery_id INT NOT NULL,
    total_price DOUBLE NOT NULL,
    date DATE NOT NULL
);
CREATE TABLE order_status(
    id INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL
);
CREATE TABLE restaurant(
    id INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL,
    phone VARCHAR(255) NOT NULL,
    address VARCHAR(255) NOT NULL,
    country VARCHAR(255) NOT NULL
);
ALTER TABLE
    orders ADD CONSTRAINT orders_id_foreign FOREIGN KEY(id) REFERENCES order_status(id);
ALTER TABLE
    customer ADD CONSTRAINT customer_user_id_foreign FOREIGN KEY(user_id) REFERENCES users(id);
ALTER TABLE
    order_dish ADD CONSTRAINT order_dish_dish_id_foreign FOREIGN KEY(dish_id) REFERENCES dish(id);
ALTER TABLE
    customer ADD CONSTRAINT customer_name_foreign FOREIGN KEY(name) REFERENCES restaurant(name);
ALTER TABLE
    jwt_tokens ADD CONSTRAINT jwt_tokens_user_id_foreign FOREIGN KEY(user_id) REFERENCES users(id);
ALTER TABLE
    orders ADD CONSTRAINT orders_status_id_foreign FOREIGN KEY(status_id) REFERENCES order_status(name);
ALTER TABLE
    orders ADD CONSTRAINT orders_customer_id_foreign FOREIGN KEY(customer_id) REFERENCES customer(id);
ALTER TABLE
    orders ADD CONSTRAINT orders_id_foreign FOREIGN KEY(id) REFERENCES delivery(id);
ALTER TABLE
    dish ADD CONSTRAINT dish_cuisine_id_foreign FOREIGN KEY(cuisine_id) REFERENCES cuisine(id);
ALTER TABLE
    order_dish ADD CONSTRAINT order_dish_order_id_foreign FOREIGN KEY(order_id) REFERENCES orders(id);

```
</detail>

# Это моя диаграмма базы данных:

![](exercise4_2/image.png)
