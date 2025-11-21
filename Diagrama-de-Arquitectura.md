###  Diagrama de Arquitectura

Volver a Diagramas: [[Diagramas]] 

## Arquitectura del Sistema

```mermaid
graph TD
    subgraph UI["Interfaz de Usuario"]
        A[Gestión de Miembros<br/>Agregar/Editar]
        B[Visualización de Mapa<br/>Geolocalización y Rutas]
        C[Árbol Genealógico<br/>Representación Gráfica]
    end

    subgraph App["Lógica de Aplicación"]
        D[Coordinador de Operaciones<br/>Ejecuta Comandos y Orquesta Procesos]
        E[Presentación de Datos<br/>y Visualizaciones]
    end

    subgraph Domain["Lógica de Negocio"]
        F[Gestión del Árbol Familiar<br/>y Relaciones]
        G[Validaciones y Reglas<br/>de Parentesco]
    end

    subgraph Infra["Infraestructura"]
        H[Almacenamiento en Memoria<br/>Grafos y Datos]
        I[Servicios de Mapas<br/>y Geocodificación]
    end

    %% Relaciones simplificadas
    A --> D
    B --> E
    C --> E
    
    D --> F
    E --> F
    
    F --> G
    F --> H
    
    E --> I
    B --> I