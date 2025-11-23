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

    subgraph CoreLayer["Capa Lógica Central"]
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
```
### Explicación de diagrama de arquitectura

El proyecto se ajusta a un modelo de arquitectura dividido en distintas capas bien definidas las cuales separan las distintas responsabilidades que debe cumplir el programa. En la **Capa de Presentación** se gestiona lo relacionado a la interfaz de usuario, controles visuales y formularios que trabajan en conjunto para ofrecer al usuario una experiencia fluida y natural con el programa. La **Capa de Coordinación** funciona como un intermediario entre la interfaz y el núcleo lógico del sistema. Esta capa incluye los archivos de presenters y coordiandores que manejan la lógica de presentación y se encargan de ejecutar tareas. 

El núcleo de la aplicación se encuentra en la **Capa Lógica Central**. Esta contiene los nodos con la información relevante de los familiares, reglas de validación de parentesco para la construcción del árbol genealógico y los métodos encargados de gestionar la lógica familiar y la relación entre estos. Por último, la **Capa de Infraestructura** proporciona la base sobre la cual opera opera el programa y donde se almacenan los datos geográficos y familiares consultados por la lógica central del programa. Esta capa se representa por medio de estructuras de datos personalizadas para la elaboración manual del grafo familiar, algoritmos de cálculo para mostrar información relevante al usuario, sistemas para el renderizado y representación geográfica en un mapa del árbol genealógico y la interacción con APIs externas. Así, se garantiza un redimiento óptimo y múltiples opciones de visualización y análisis del árbol genealógico.