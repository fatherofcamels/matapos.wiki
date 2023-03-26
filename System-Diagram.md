# System Diagram

***
### Sequence Diagram
```mermaid
sequenceDiagram
    actor User
    participant GUI
    participant Camera
    participant DB
    participant Loadcell

    Camera --> GUI: show picture
    activate DB
    Camera --> DB :check 
    DB --> Loadcell: wakeup
    activate Loadcell
    Loadcell -> DB: Weight
    DB --> GUI: display product
    deactivate Loadcell
    deactivate DB 
```



