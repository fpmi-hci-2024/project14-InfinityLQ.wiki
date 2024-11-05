### Упростите управление данными и запросы. Он содержит всю информацию, связанную с заказами, блюдами, пользователями, ресторанами, клиентами и т. д.

 Поле | Смысл поля | Тип данных
--|--|--
delivery_id | Уникальный идентификатор товара | INTEGER
delivery_date | Дата доставки               | DATE
delivery_address | Адрес доставки          | TEXT
delivery_price | Стоимость доставки         | DOUBLE PRECISION
order_dish_id | Уникальный идентификатор заказа блюда | INTEGER
order_id    | Идентификатор заказа           | INTEGER
dish_id     | Идентификатор блюда            | INTEGER
dish_quantity | Количество блюда            | INTEGER
dish_name   | Название блюда                 | VARCHAR(255)
cuisine_id  | Идентификатор кухни            | INTEGER
dish_price  | Цена блюда                     | DOUBLE PRECISION
dish_country | Страна заказчика (Беларусь/Китай) | VARCHAR(255)
cuisine_name | Название кухни                | VARCHAR(255)
jwt_token_id | Уникальный идентификатор JWT токена | INTEGER
jwt_published | Время публикации JWT токена  | TIMESTAMP(0) WITHOUT TIME ZONE
jwt_token   | Содержимое JWT токена          | TEXT
user_id     | Идентификатор пользователя     | INTEGER
user_login  | Логин пользователя             | VARCHAR(255)
user_password | Пароль пользователя          | VARCHAR(255)
user_role   | Роль пользователя              | VARCHAR(255) CHECK ("role" IN(''))
order_status_id | Уникальный идентификатор статуса заказа | INTEGER
order_status_name | Название статуса заказа  | VARCHAR(255)
restaurant_id | Уникальный идентификатор ресторана | INTEGER
restaurant_name | Название ресторана         | VARCHAR(255)
restaurant_email | Электронная почта ресторана | VARCHAR(255)
restaurant_phone | Телефон ресторана         | VARCHAR(255)
estaurant_address | Уникальный идентификатор заказа | VARCHAR(255)
restaurant_country | Страна покупателя (Беларусь/Китай) | VARCHAR(255)
order_customer_id | Идентификатор клиента    | INTEGER
order_status_id | Идентификатор статуса заказа | INTEGER
order_delivery_id | Идентификатор доставки   | INTEGER
order_total_price | Общая стоимость заказа   | DOUBLE PRECISION
order_date  | Дата заказа                    | DATE
customer_id | Уникальный идентификатор клиента | INTEGER
customer_name | Имя клиента                  | VARCHAR(255)
customer_email | Электронная почта клиента   | VARCHAR(255)
customer_phone | Телефон клиента             | VARCHAR(255)
customer_state_id | Идентификатор состояния клиента | INTEGER
customer_user_id | Идентификатор пользователя | INTEGER