### Введение

В данном коде представлена схема базы данных, описывающая структуру данных для системы управления блогом. Схема иллюстрирует сущности и связи между ними.

#### Описание сущностей:

1. **User (Пользователь)**
   - **ID**: уникальный идентификатор пользователя.
   - **username**: имя пользователя для входа в систему.
   - **password**: пароль для аутентификации.

2. **Article (Статья)**
   - **ID**: уникальный идентификатор статьи.
   - **title**: заголовок статьи.
   - **content**: содержание статьи.

3. **Comment (Комментарий)**
   - **ID**: уникальный идентификатор комментария.
   - **text**: текст комментария.

#### Связи между сущностями:

- **User ||--o{ Article**: Пользователь может писать множество статей.
- **Article ||--o{ Comment**: Статья может иметь множество комментариев.

<details>
    <summary>Схема базы данных на языке PlantUML</summary>

```plantuml
@startuml ERDiagram
entity User {
  +ID : int
  +username : string
  +password : string
}

entity Article {
  +ID : int
  +title : string
  +content : string
}

entity Comment {
  +ID : int
  +text : string
}

User ||--o{ Article : writes
Article ||--o{ Comment : has
@enduml
```
</details>

![](ERDiagram/ERDiagram.png)
