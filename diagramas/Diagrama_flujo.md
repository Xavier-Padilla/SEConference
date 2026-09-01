```mermaid
flowchart TD
A([INICIO]) --> B[/Registrar/]
    B --> C{¿Datos Completos?}
    
    C -- No --> D[/Mostrar Datos faltantes/]
    D --> H([Fin])
    
    C -- Si --> E{¿El correo existe?}
    
    E -- Si --> F[/Advertencia/]
    F --> H
    
    E -- No --> G[/Registro/]
    G --> H

```