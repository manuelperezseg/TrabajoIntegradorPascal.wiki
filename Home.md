## Diagrama de Despliegue
```mermaid
flowchart TB
    subgraph Nodo1["Dispositivo del usuario"]
        Browser["Navegador (Angular SPA)"]
    end

    subgraph Nodo2["Servidor de aplicación"]
        App["ASP.NET Core + ABP\n(HttpApi/Host, Application, Domain, EFCore)"]
    end

    subgraph Nodo3["Servidor de base de datos"]
        SQL[("SQL Server")]
    end

    subgraph Nodo4["Sistema externo"]
        OFF["Open Food Facts"]
    end

    Browser -->|HTTPS| App
    App -->|SQL| SQL
    App -->|HTTPS| OFF`

```