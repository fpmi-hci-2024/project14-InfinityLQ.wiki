<details>
    <summary>Диаграмма пакетов  на языке PlantUML</summary>

@startuml PackageDiagram
package "User Management" {
  [User]
  [Admin]
}

package "Article Management" {
  [Article]
  [Comment]
}
@enduml

</details>

![](PackageDiagram/PackageDiagram.png)