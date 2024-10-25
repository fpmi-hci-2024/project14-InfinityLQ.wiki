<details>
    <summary>Диаграмма 1:Процесс добавления статьи на языке PlantUML</summary>

@startuml AddArticle
start
:Выбор опции "Добавить статью";
:Заполнение формы;
if (Форма заполнена?) then (да)
    :Сохранение статьи;
    :Отображение сообщения о успешном добавлении;
else (нет)
    :Отображение сообщения об ошибке;
endif
stop
@enduml

</details>

<details>
    <summary>Диаграмма 2: Процесс просмотра статьи на языке PlantUML</summary>

@startuml ViewArticle
start
:Выбор статьи из списка;
:Отображение содержания статьи;
if (Есть комментарии?) then (да)
    :Отображение комментариев;
else (нет)
    :Отображение сообщения "Нет комментариев";
endif
stop
@enduml

</details>

![](ActivityDiagrams/AddArticle.png)
![](ActivityDiagrams/ViewArticle.png)

