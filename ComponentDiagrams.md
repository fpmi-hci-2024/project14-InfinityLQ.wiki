<details>
    <summary>Диаграммы компонентов на языке PlantUML</summary>

@startuml ComponentDiagram
package "Blog System" {
  [Web Interface] --> [Article Management]
  [Article Management] --> [Database]
}
@enduml


</details>


![](Component/ComponentDiagram.png)