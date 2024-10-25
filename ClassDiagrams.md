
<details>
    <summary>Класс 1: Пользователь на языке PlantUML</summary>

@startuml ClassDiagram_User
class User {
  +String username
  +String password
  +login()
  +logout()
}
@enduml

</details>


<details>
    <summary>Класс 2: Статья на языке PlantUML</summary>

@startuml ClassDiagram_Article
class Article {
  +String title
  +String content
  +Date publishedDate
  +addComment(Comment comment)
}
@enduml

</details>

<details>
    <summary>Класс 3: Комментарий на языке PlantUML</summary>

@startuml ClassDiagram_Comment
class Comment {
  +String author
  +String text
  +Date date
}
@enduml

</details>

<details>
    <summary>Класс 4: Администратор на языке PlantUML</summary>

@startuml ClassDiagram_Admin
class Admin {
  +createArticle(Article article)
  +editArticle(Article article)
  +deleteArticle(Article article)
}
@enduml

</details>


<details>
    <summary>Класс 5: Блог на языке PlantUML</summary>

@startuml ClassDiagram_Blog
class Blog {
  +List<Article> articles
  +addArticle(Article article)
  +removeArticle(Article article)
}
@enduml

</details>

![](ClassDiagram/ClassDiagram_User.png)
![](ClassDiagram/ClassDiagram_Article.png)
![](ClassDiagram/ClassDiagram_Comment.png)
![](ClassDiagram/ClassDiagram_Admin.png)
![](ClassDiagram/ClassDiagram_Blog.png)

