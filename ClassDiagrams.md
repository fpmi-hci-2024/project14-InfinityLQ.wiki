### Введение

В данном коде представлены классы, описывающие структуру системы управления блогом. Каждый класс имеет свои атрибуты и методы, которые определяют его функциональность.

1. **Класс 1: Пользователь**
   - Атрибуты: `username`, `password`.
   - Методы: `login()`, `logout()`.

<details>
    <summary>Класс 1: Пользователь на языке PlantUML</summary>

```plantuml
@startuml ClassDiagram_User
class User {
  +String username
  +String password
  +login()
  +logout()
}
@enduml
```
</details>

![](ClassDiagram/ClassDiagram_User.png)

2. **Класс 2: Статья**
   - Атрибуты: `title`, `content`, `publishedDate`.
   - Метод: `addComment(Comment comment)`.

<details>
    <summary>Класс 2: Статья на языке PlantUML</summary>

```plantuml

@startuml ClassDiagram_Article
class Article {
  +String title
  +String content
  +Date publishedDate
  +addComment(Comment comment)
}
@enduml
```
</details>


![](ClassDiagram/ClassDiagram_Article.png)


3. **Класс 3: Комментарий**
   - Атрибуты: `author`, `text`, `date`.

<details>
    <summary>Класс 3: Комментарий на языке PlantUML</summary>

```plantuml
@startuml ClassDiagram_Comment
class Comment {
  +String author
  +String text
  +Date date
}
@enduml
```
</details>

![](ClassDiagram/ClassDiagram_Comment.png)

4. **Класс 4: Администратор**
   - Методы: `createArticle(Article article)`, `editArticle(Article article)`, `deleteArticle(Article article)`.

<details>
    <summary>Класс 4: Администратор на языке PlantUML</summary>

```plantuml
@startuml ClassDiagram_Admin
class Admin {
  +createArticle(Article article)
  +editArticle(Article article)
  +deleteArticle(Article article)
}
@enduml
```
</details>


![](ClassDiagram/ClassDiagram_Admin.png)

5. **Класс 5: Блог**
   - Атрибут: `articles` (список статей).
   - Методы: `addArticle(Article article)`, `removeArticle(Article article)`.

<details>
    <summary>Класс 5: Блог на языке PlantUML</summary>
    
```plantuml
@startuml ClassDiagram_Blog
class Blog {
  +List<Article> articles
  +addArticle(Article article)
  +removeArticle(Article article)
}
@enduml
```
</details>

![](ClassDiagram/ClassDiagram_Blog.png)