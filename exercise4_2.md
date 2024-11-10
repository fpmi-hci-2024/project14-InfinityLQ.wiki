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

# Это моя диаграмма базы данных:

<iframe width="800" height="600" src="/home/lq/hciproject/project14-InfinityLQ.wiki/image.png" frameborder="0" allowfullscreen></iframe>
