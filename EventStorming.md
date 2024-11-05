### Введение

В данном коде представлены три диаграммы, иллюстрирующие различные аспекты системы управления рецептами и комментариями. Каждая диаграмма фокусируется на определенных процессах и взаимодействиях между сущностями.

#### 1. Большая карта

- **User (Пользователь)**
  - Может просматривать рецепты, комментировать их и подписываться на рассылку.
  
- **Recipe (Рецепт)**
  - Содержит методы для создания, редактирования и удаления рецептов.
  
- **Comment (Комментарий)**
  - Позволяет добавлять, редактировать и удалять комментарии.

Взаимодействия:
- Пользователь взаимодействует с рецептами и комментариями.
- Рецепт может иметь множество комментариев.

#### 2. Моделирование процессов

- **RecipeCreation (Создание рецепта)**
  - Процесс включает ввод ингредиентов и инструкций, а также отправку рецепта.
  
- **Commenting (Комментирование)**
  - Пользователь может просмотреть рецепт и оставить комментарий.

Поток:
- Процесс комментирования доступен после просмотра рецепта.

#### 3. Разработка программного обеспечения

- **User (Пользователь)**
  - Имеет уникальный идентификатор, имя и email.

- **Recipe (Рецепт)**
  - Содержит уникальный идентификатор, заголовок, ингредиенты и инструкции.
  
- **Comment (Комментарий)**
  - Имеет уникальный идентификатор, идентификатор пользователя и рецепта, а также содержание комментария.

Взаимодействия:
- Пользователь создает рецепты и пишет комментарии к ним.
- Рецепт может иметь множество комментариев.

<details>
    <summary>Большая карта на языке PlantUML</summary>

```plantuml
@startuml
!define RECTANGLE class
RECTANGLE User {
    +view recipes
    +comment on recipes
    +subscribe to newsletter
}

RECTANGLE Recipe {
    +create
    +edit
    +delete
}

RECTANGLE Comment {
    +add
    +edit
    +delete
}

User --> Recipe : interacts
User --> Comment : interacts
Recipe --> Comment : has
@enduml
```
</details>

<details>
    <summary>Моделирование процессов на языке PlantUML</summary>

```plantuml
@startuml
!define RECTANGLE class
RECTANGLE RecipeCreation {
    +start
    +input ingredients
    +input instructions
    +submit
}

RECTANGLE Commenting {
    +view recipe
    +write comment
    +submit comment
}

RecipeCreation --> Commenting : user can comment after viewing
@enduml
```
</details>

<details>
    <summary>Разработка программного обеспечения на языке PlantUML</summary>

```plantuml
@startuml
!define RECTANGLE class
RECTANGLE User {
    +userId
    +name
    +email
}

RECTANGLE Recipe {
    +recipeId
    +title
    +ingredients
    +instructions
}

RECTANGLE Comment {
    +commentId
    +userId
    +recipeId
    +content
}

User --> Recipe : creates
Recipe --> Comment : has
User --> Comment : writes
@enduml
```
</details>

![](EventStorming/EventStorming.png)
![](EventStorming/EventStorming-1.png)
![](EventStorming/EventStorming-2.png)
