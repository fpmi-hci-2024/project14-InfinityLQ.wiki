<details>
    <summary>Диаграмма развертывания на языке PlantUML</summary>

@startuml DeploymentDiagram
node "Web Server" {
  artifact "Web Application"
}

node "Database Server" {
  database "Blog Database"
}
@enduml

</details>

![](Deployment/DeploymentDiagram.png)