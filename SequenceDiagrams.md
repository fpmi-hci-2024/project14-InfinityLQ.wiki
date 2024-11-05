### Введение

В данном коде представлены последовательные диаграммы, описывающие ключевые процессы взаимодействия пользователей и администраторов с системой управления статьями.

1. **Диаграмма 1: Процесс входа в систему**
   - Пользователь вводит свои учетные данные.
   - Система проверяет эти данные и подтверждает успешный вход.

2. **Диаграмма 2: Процесс добавления статьи**
   - Администратор инициирует добавление статьи.
   - Система запрашивает данные статьи и подтверждает ее добавление.

3. **Диаграмма 3: Процесс редактирования статьи**
   - Администратор запрашивает редактирование статьи.
   - Система предоставляет текущие данные для редактирования и подтверждает обновление.

4. **Диаграмма 4: Процесс удаления статьи**
   - Администратор инициирует удаление статьи.
   - Система запрашивает подтверждение удаления и подтверждает его.

5. **Диаграмма 5: Процесс просмотра статьи**
   - Пользователь запрашивает просмотр статьи.
   - Система отправляет содержание статьи.
   
<details>
    <summary>Диаграмма 1: Процесс входа в систему на языке PlantUML</summary>

```plantuml
@startuml SequenceDiagram_Login
actor User
participant "Login System" as LS

User -> LS : Ввод имени пользователя и пароля
LS -> User : Проверка учетных данных
User -> LS : Запрос на вход
LS --> User : Успешный вход
@enduml
```
</details>

<details>
    <summary>Диаграмма 2: Процесс добавления статьи на языке PlantUML</summary>

```plantuml
@startuml SequenceDiagram_AddArticle
actor Admin
participant "Article Management" as AM

Admin -> AM : Добавить статью
AM -> Admin : Запрос данных статьи
Admin -> AM : Передать данные статьи
AM --> Admin : Подтверждение добавления
@enduml
```
</details>

<details>
    <summary>Диаграмма 3: Процесс редактирования статьи на языке PlantUML</summary>

```plantuml
@startuml SequenceDiagram_EditArticle
actor Admin
participant "Article Management" as AM

Admin -> AM : Редактировать статью
AM -> Admin : Запрос текущих данных статьи
Admin -> AM : Передать обновленные данные
AM --> Admin : Подтверждение обновления
@enduml
```
</details>

<details>
    <summary>Диаграмма 4: Процесс удаления статьи на языке PlantUML</summary>

```plantuml
@startuml SequenceDiagram_DeleteArticle
actor Admin
participant "Article Management" as AM

Admin -> AM : Удалить статью
AM -> Admin : Запрос подтверждения
Admin -> AM : Подтверждение удаления
AM --> Admin : Подтверждение удаления
@enduml
```
</details>

<details>
    <summary>Диаграмма 5: Процесс просмотра статьи на языке PlantUML</summary>

```plantuml
@startuml SequenceDiagram_ViewArticle
actor User
participant "Article Management" as AM

User -> AM : Запрос на просмотр статьи
AM -> User : Отправка содержания статьи
@enduml
```
</details>

![](Sequence/SequenceDiagram_Login.png)
![](SSequence/equenceDiagram_AddArticle.png)
![](Sequence/SequenceDiagram_EditArticle.png)
![](Sequence/SequenceDiagram_DeleteArticle.png)
![](Sequence/SequenceDiagram_ViewArticle.png)
