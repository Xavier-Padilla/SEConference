```mermaid
flowchart TD
    A([Inicio]) --> B[/Capturar datos del asistente/]
    B --> C{¿Datos completos?}
    C -- Si --> D[/Registrar Asistente/]
    D --> E[/Mostrar Confirmación/]
    C -- No --> F[/Mostrar datos faltantes/]
    E --> G([Fin])
    F --> E

```