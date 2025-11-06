###  Diagrama de Arquitectura

Volver a Diagramas: [[Diagramas]] 

## Arquitectura del Sistema

```mermaid
graph TD
    subgraph Interfaz["Interfaz de Usuario"]
        Gestion[WinForms Gestión<br/>Agregar/Editar Miembros]
        Mapa[Mapa Interactivo<br/>Visualización GMap.NET]
        Stats[Panel de Estadísticas<br/>Distancia promedio y Relaciones]
    end

    subgraph Nucleo["Grafo Árbol Genealógico"]
        Calculador[Lógica de Cálculo<br/>Distancia entre nodos]
        Validacion[Validación<br/>Árbol familiar válido]
        Procesador[Construcción Grafo<br/>Conexiones entre nodos]
    end

    subgraph Datos["Datos en Memoria"]
        Familia[Árbol Familiar<br/>Relaciones Parentales]
        Geo[Grafo Geográfico<br/>Coordenadas y Conexiones]
    end

    Interfaz --> Nucleo
    Nucleo --> Datos
    Mapa -.-> Calculador
