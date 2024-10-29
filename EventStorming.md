<details>
    <summary>Большая карта на языке PlantUML</summary>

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

</details>

<details>
    <summary>Моделирование процессов на языке PlantUML</summary>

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

</details>

<details>
    <summary>Разработка программного обеспечения на языке PlantUML</summary>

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

</details>

![](EventStorming/EventStorming.png)
![](EventStorming/EventStorming-1.png)
![](EventStorming/EventStorming-2.png)

### Введение

В этом разделе мы используем PlantUML для визуализации различных аспектов системы. Мы разделим их на три основных части: большая карта, моделирование процессов и разработка программного обеспечения. Каждая часть демонстрирует отношения между пользователями, рецептами и комментариями, а также то, как эти функции реализованы в системе.
