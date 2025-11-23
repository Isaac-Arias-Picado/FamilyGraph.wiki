###  Diagrama de Arquitectura

Volver a Diagramas: [[Diagramas]] 

## Arquitectura del Sistema

```mermaid
graph TD
    subgraph PresentationLayer["Capa de Presentación"]
        A[Interfaces de Usuario]
        B[Controles Visuales]
        C[Formularios]
    end

    subgraph CoordinationLayer["Capa de Coordinación"]
        D[Coordinadores y Presenters]
        E[Ejecutores de Tareas]
    end

    subgraph CoreLayer["Lógica Central"]
        G[Nodos de Familiares]
        H[Reglas y Validaciones de Parentesco]
        I[Métodos Lógica Familiar]
    end

    subgraph InfrastructureLayer["Capa de Infraestructura"]
        K[Estructuras de Datos Custom]
        L[Algoritmos y Cálculos]
        M[Renderizado Gráfico]
        N[APIs/Librerías Externas]
    end

    A --> D
    B --> D
    C --> D
    D --> E
    E --> G
    E --> H
    E --> I
    G --> I
    H --> I
    E --> K
    E --> L
    E --> M
    E --> N
    M --> N
    L --> N