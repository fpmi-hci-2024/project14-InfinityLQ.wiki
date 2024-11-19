# API Кухни Китая и Беларуси

## Версия
1.0.0

## Конечные точки

<details></detasil>
<summary>Развернуть для просмотра кода OpenAPI</summary>

```yaml
openapi: 3.0.0
info:
  title: API Кухни Китая и Беларуси
  version: 1.0.0
paths:
  /register:
    post:
      summary: Регистрация пользователя
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                username:
                  type: string
                password:
                  type: string
      responses:
        '200':
          description: Успешная регистрация
        '400':
          description: Ошибка запроса

  /login:
    post:
      summary: Аутентификация пользователя
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                username:
                  type: string
                password:
                  type: string
      responses:
        '200':
          description: Успешная аутентификация
        '401':
          description: Неверные учетные данные

  /recipes:
    get:
      summary: Получить список рецептов
      security:
        - bearerAuth: []
      responses:
        '200':
          description: Список рецептов
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Recipe'

  /recipe:
    post:
      summary: Добавить новый рецепт
      security:
        - bearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Recipe'
      responses:
        '200':
          description: Рецепт успешно добавлен
        '400':
          description: Ошибка запроса

  /recipe/{recipe_id}:
    get:
      summary: Получить рецепт по ID
      security:
        - bearerAuth: []
      parameters:
        - name: recipe_id
          in: path
          required: true
          schema:
            type: integer
      responses:
        '200':
          description: Информация о рецепте
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Recipe'
        '404':
          description: Рецепт не найден

    put:
      summary: Обновить рецепт по ID
      security:
        - bearerAuth: []
      parameters:
        - name: recipe_id
          in: path
          required: true
          schema:
            type: integer
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Recipe'
      responses:
        '200':
          description: Рецепт успешно обновлен
        '404':
          description: Рецепт не найден

    delete:
      summary: Удалить рецепт по ID
      security:
        - bearerAuth: []
      parameters:
        - name: recipe_id
          in: path
          required: true
          schema:
            type: integer
      responses:
        '200':
          description: Рецепт успешно удален
        '404':
          description: Рецепт не найден

components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
      schemas:
    Recipe:
      type: object
      properties:
        id:
          type: integer
          example: 1
        title:
          type: string
          example: "Пекинская утка"
        description:
          type: string
          example: "Классическое китайское блюдо с хрустящей кожей."
        ingredients:
          type: array
          items:
            type: string
            example: "Утка"
        instructions:
          type: string
          example: "1. Замариновать утку. 2. Запечь в духовке при высокой температуре."
servers:
  - description: SwaggerHub API Auto Mocking
    url: https://virtserver.swaggerhub.com/L13111395501/lab4_4/1.0.0

```
</detasil>