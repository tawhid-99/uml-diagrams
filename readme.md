# Use Case Diagram

![alt text](<images/Untitled Diagram.drawio.png>)

# Class Diagram

```mermaid
classDiagram

    class User {
        +String userId
        +String name
        +String email
        +askQuery()
        +viewDashboard()
    }

    class QueryProcessor {
        +String prompt
        +String generatedSQL
        +processPrompt()
        +validateQuery()
    }

    class AIEngine {
        +String modelName
        +String schemaContext
        +generateSQL()
        +summarizeResults()
    }

    class DatabaseManager {
        +String connectionString
        +String dbType
        +connectDB()
        +executeQuery()
    }

    class Visualization {
        +String chartType
        +Object dashboardData
        +generateChart()
        +createDashboard()
    }

    User "+1..*" --> "+1..*" QueryProcessor : submits query
    QueryProcessor "+1" --> "+1" AIEngine : sends prompt
    AIEngine "+1" --> "+1" DatabaseManager : executes SQL
    DatabaseManager "+1..*" --> "+1..*" Visualization : provides data
```

# Activity Diagram

![alt text](<images/activity diagram.drawio.png>)

# Component Diagram

![alt text](<images/component diagram.png>)

# Deployment Diagram

![alt text](<images/deployment diagram.png>)