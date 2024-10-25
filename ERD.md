<details>
    <summary>Схема базы данных на языке PlantUML</summary>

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

</details>

![](ERDiagram/ERDiagram.png)