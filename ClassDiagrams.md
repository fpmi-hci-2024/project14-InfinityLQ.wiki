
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

### Введение

В данном коде представлены классы, описывающие структуру системы управления блогом. Каждый класс имеет свои атрибуты и методы, которые определяют его функциональность.

1. **Класс 1: Пользователь**
   - Атрибуты: `username`, `password`.
   - Методы: `login()`, `logout()`.

2. **Класс 2: Статья**
   - Атрибуты: `title`, `content`, `publishedDate`.
   - Метод: `addComment(Comment comment)`.

3. **Класс 3: Комментарий**
   - Атрибуты: `author`, `text`, `date`.

4. **Класс 4: Администратор**
   - Методы: `createArticle(Article article)`, `editArticle(Article article)`, `deleteArticle(Article article)`.

5. **Класс 5: Блог**
   - Атрибут: `articles` (список статей).
   - Методы: `addArticle(Article article)`, `removeArticle(Article article)`.