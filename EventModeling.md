# Спецификация проекта блога "Кухня Китая и Беларуси"

## Функциональные требования

Функциональные требования представлены в виде диаграммы Use Case и сценария одного из вариантов использования.

### Use Case диаграмма

Пример функциональных требований в виде диаграммы:

Brain Storming and The Plot

<details>
    <summary>Код диаграммы на языке PlantUML</summary>

```plantuml
@startuml
!include_once https://raw.githubusercontent.com/chilit-nl/plantuml-event-modeling/main/event-modeling-lib.iuml

$enableAutoAlias()
$enableAutoSpacing()

$event(Order Placed)
$event(Order Paid)
$event(Order Shipped)
$event(Dish Viewed)
$event(Menu Browsed)

$renderEventModelingDiagram()
@enduml
```
</details>

![](EventModeling/EventModeling.png)


# The Story Board

Чтобы лучше понять процессы системы, ниже приведено визуальное представление интерфейсов и операций, связанных с каждым событием.

<details>
    <summary>Код диаграммы на языке PlantUML</summary>

```plantuml
@startuml
!include_once https://raw.githubusercontent.com/chilit-nl/plantuml-event-modeling/main/event-modeling-lib.iuml

$enableAutoAlias()
$enableAutoSpacing()

+   $wireframe(Menu Screen)
$event(Menu Browsed)

+   $wireframe(Dish Detail Screen)
$event(Dish Viewed)

+   $wireframe(Order Confirmation Screen)
$event(Order Placed)

+   $wireframe(Payment Screen)
$event(Order Paid)

+   $wireframe(Shipping Notification Screen)
$event(Order Shipped)

$renderEventModelingDiagram()
@enduml
```
</details>

![](EventModeling/EventModeling-1.png)

# Identify Inputs

Определим входные данные системы и связанные с ними процессы, используя следующий код на языке PlantUML:

<details>
    <summary>Код диаграммы на языке PlantUML</summary>

```plantuml
@startuml
!include_once https://raw.githubusercontent.com/chilit-nl/plantuml-event-modeling/main/event-modeling-lib.iuml

$enableAutoAlias()
$enableAutoSpacing()

$wireframe(Menu Screen)
+   $command(View Dish)
$event(Dish Viewed)

$wireframe(Order Confirmation Screen)
+   $command(Place Order)
$event(Order Placed)

$wireframe(Payment Screen)
+   $command(Make Payment)
$event(Order Paid)

$wireframe(Shipping Notification Screen)
+   $command(Notify Shipping)
$event(Order Shipped)

$renderEventModelingDiagram()
@enduml
```
</details>

![](EventModeling/EventModeling-2.png)



# Organize into Swimlanes

Для лучшей организации функций мы можем использовать диаграмму с плавательными дорожками (swimlanes), чтобы отобразить действия различных ролей:

<details>
    <summary>Код диаграммы на языке PlantUML</summary>

```plantuml
@startuml
!include_once https://raw.githubusercontent.com/chilit-nl/plantuml-event-modeling/main/event-modeling-lib.iuml

$enableAutoAlias()
$enableAutoSpacing()

+   $configureWireframeLane(Customer)
+   $configureWireframeLane(System)

+   $configureEventLane(Ordering)
+   $configureEventLane(Payment)
+   $configureEventLane(Shipping)

!   $wireframe(Menu Screen, Customer)
$command(View Dish)
!   $event(Dish Viewed, Ordering)

!   $wireframe(Order Confirmation Screen, Customer)
$command(Place Order)
!   $event(Order Placed, Ordering)

!   $wireframe(Payment Screen, System)
$command(Make Payment)
!   $event(Order Paid, Payment)

!   $wireframe(Shipping Notification Screen, System)
$command(Notify Shipping)
!   $event(Order Shipped, Shipping)

$renderEventModelingDiagram()
@enduml
```
</details>

![](EventModeling/EventModeling-3.png)

