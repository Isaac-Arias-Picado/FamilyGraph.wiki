### Diagrama de Clases

Volver a Diagramas: [[Diagramas]] 

## Estructura de Clases

```mermaid
classDiagram
    direction TB

    class FamilyGraph {
        +Dictionary~string, Person~ people
        +Dictionary~string, LinkedList~string~~ children
        +Dictionary~string, LinkedList~string~~ parents
        +AddPerson(name, latitude, longitude, cedula, fechaNacimiento, estaVivo, fechaFallecimiento, photoPath) void
        +AddRelationship(parent, child) void
        +GetPerson(name) Person
        +GetChildren(person) LinkedList~string~
        +GetParents(person) LinkedList~string~
        +GetPeople() LinkedList~string~
        +UpdatePersonName(oldName, newName) bool
    }

    class Person {
        +string Name
        +double Latitude
        +double Longitude
        +string PhotoPath
        +string Cedula
        +DateTime FechaNacimiento
        +DateTime? FechaFallecimiento
        +bool EstaVivo
        +int Edad
    }

    class Dictionary~K,V~ {
        -int GetHash(K key)
        +Add(key, value) void
        +Get(key) V
        +ContainsKey(key) bool
        +Keys() LinkedList~K~
        +Remove(key) bool
    }

    class LinkedList~T~ {
        +int Count
        +Add(data) void
        +Get(index) T
        +RemoveAt(index) void
        +Contains(data) bool
        +GetEnumerator() IEnumerator~T~
    }

    class GraphPathFinder {
        +Dijkstra(graphService, source, treatAsUndirected, useCompleteGraph) (Dictionary~string, double~, Dictionary~string, string~)
        -Enqueue(pq, key, node) void
        -TryDequeueMin(pq, minKey, node) bool
        -ContainsIgnoreCase(list, value) bool
    }

    class IFamilyGraph {
        <<interface>>
        +AddPerson(name, latitude, longitude, cedula, fechaNacimiento, estaVivo, fechaFallecimiento, photoPath) void
        +AddRelationship(parent, child) void
        +GetPerson(name) Person
        +GetChildren(person) LinkedList~string~
        +GetParents(person) LinkedList~string~
        +GetPeople() LinkedList~string~
        +UpdatePersonName(oldName, newName) bool
    }

    class IMapView {
        <<interface>>
        +string Description
        +double Latitude
        +double Longitude
        +AddPhotoMarker(name, lat, lng, tooltip, photo) void
        +AddStandardMarker(name, lat, lng, tooltip) void
        +AddTemporaryMarker(lat, lng, tooltip) void
        +ClearTemporaryMarker() void
        +ClearAllMarkers() void
        +DrawRoutes(routes) void
        +DrawLabeledSegments(segments) void
        +CenterMap(lat, lng) void
        +UpdateStatistics(text) void
        +RefreshMap() void
        +RefreshGrid(dataSource) void
        +ShowMessage(message, caption) void
        +SelectGridRow(personName) void
        +UpdateSelectionInfo(text) void
        +SetUIMode(isSelectionMode, isReadOnly) void
        +AddOrUpdateMarker(name, lat, lng) void
        +RemoveMarker(name) void
        +CloseView(dialogResult) void
    }

    class IValidationService {
        <<interface>>
        +CanAddRoot(personName) ValidationResult
        +CanAddSuccessor(parentName, successorName) ValidationResult
        +CanAddPredecessor(childName, predecessorName) ValidationResult
        +ValidatePersonName(name) ValidationResult
        +CanAddRelationship(parentName, childName) ValidationResult
    }

    class GraphService {
        +IFamilyGraph familyGraph
        +IValidationService validator
        +AddPerson(name, latitude, longitude, cedula, fechaNacimiento, estaVivo, fechaFallecimiento, photoPath) bool
        +AddRelationship(parent, child) bool
        +GetChildren(personName) LinkedList~string~
        +GetParents(personName) LinkedList~string~
        +GetPeople() LinkedList~string~
        +GetPerson(name) Person
        +UpdatePersonName(oldName, newName) bool
        +ValidateAddRoot(personName) ValidationResult
        +ValidateAddSuccessor(parentName, successorName) ValidationResult
        +ValidateAddPredecessor(childName, predecessorName) ValidationResult
    }

    class GraphValidator {
        +IFamilyGraph familyGraph
        +CanAddRoot(personName) ValidationResult
        +CanAddSuccessor(parentName, successorName) ValidationResult
        +CanAddPredecessor(childName, predecessorName) ValidationResult
        +ValidatePersonName(name) ValidationResult
        +CanAddRelationship(parentName, childName) ValidationResult
    }

    class ValidationResult {
        +bool IsValid
        +string Message
        +Valid() ValidationResult
        +Invalid(message) ValidationResult
    }

    class DistanceCalculation {
        +CalculateDistance(point1, point2) double
    }

    class CalculateStatistics {
        +FindFurthestPair(members) (string, string, double)
        +FindClosestPair(members) (string, string, double)
        +CalculateAverageDistance(members) double
    }

    class VisualNode {
        +string Name
        +int X
        +int Y
        +Color Color
        +Size Size
        +Image CachedImage
        +Rectangle GetBounds()
        +Point GetCenter()
        +void DisposeImage()
    }

    class DrawingService {
        -const int NodeWidth
        -const int NodeHeight
        -const int CoupleSpacing
        -Dictionary~string, string~ _coupleRelationships
        -Dictionary~string, Image~ _imageCache
        +DrawTree(g, nodes, graphService) void
        -DetectCouples(nodes, graphService) void
        -DrawConnections(g, nodes, graphService) void
        -DrawCoupleConnections(g, pen, nodes) void
        -DrawParentChildConnections(g, pen, nodes, graphService) void
        -DrawNodes(g, nodes, graphService) void
        -DrawNode(g, node, person) void
        -DrawCircularImage(g, node, person) void
        -DrawCircularPlaceholder(g, node) void
        -CalculateImageSize(original, max) Size
        -DrawNameBelowNode(g, node, name) void
    }

    class LayoutService {
        -const int BaseHorizontalSpacing
        -const int VerticalSpacing
        -const int NodeWidth
        -const int NodeHeight
        -const int MinimumSpacing
        -const int CoupleSpacing
        +CalculateLayout(people, graphService) List~VisualNode~
        +BuildLayout(people, graphService) List~VisualNode~
        -CalculateLevels(nodes, graphService) Dictionary~int, List~VisualNode~~
        -AssignLevelsRecursively(node, nodes, graphService, depth, processed, currentLevel) void
        -DetectCouples(nodes, graphService, couples) void
        -CalculateNodePositions(nodes, levels, graphService, couples) void
        -GetBlockChildrenCenterX(block, graphService, positionedNodes) int
        -PositionBlock(block, x, y, couples, spacing, nodeByName) void
        -AdjustLayoutForCentering(allBlocksByLevel, graphService, nodeByName, spacing, couples) void
        -GetChildrenOfBlock(block, graphService, nodeByName) List~VisualNode~
        -CreateFamilyBlocks(levelNodes, graphService, couples, spacing) List~Block~
        -GetSiblings(node, levelNodes, graphService) IEnumerable~VisualNode~
        -CalculateDynamicSpacing(treeDepth) int
    }

    class MapPresenter {
        +IMapView view
        +GraphService graphService
        +DistanceCalculation distanceCalculator
        +CalculateStatistics statisticsCalculator
        +GraphPathFinder graphPathFinder
        +SetMode(isSelectionMode) void
        -OnMapRightClicked(sender, e) void
        -OnMarkerRightClicked(sender, markerId) void
        -OnViewLoaded(sender, e) void
        -OnAcceptButtonClicked(sender, e) void
        -OnReturnButtonClicked(sender, e) void
        -OnMapDoubleClicked(sender, point) void
        -OnMarkerClicked(sender, markerId) void
        -OnGridCellClicked(sender, personName) void
        -OnEscapeKeyPressed(sender, e) void
        -UpdateSelectionDetails(person) void
        +LoadDataAndRefreshView() void
        -GetCircularPhoto(path) Bitmap
        +UpdateStatistics() void
        +AddOrUpdateMarker(name, lat, lng) void
        +RemoveMarker(name) void
        -ShowDistancesUsingDijkstra(originName) void
        -ShowGraphPathsWithFamilyDistances(originName) void
        -ReconstructPath(previous, origin, destination) List~string~
        +Dispose() void
    }

    class MapForm {
        +double SelectedLatitude
        +double SelectedLongitude
        +string Description
        +double Latitude
        +double Longitude
        +MapForm_Load(sender, e) void
        +AddPhotoMarker(name, lat, lng, tooltip, photo) void
        +AddStandardMarker(name, lat, lng, tooltip) void
        +AddTemporaryMarker(lat, lng) void
        +AddTemporaryMarker(lat, lng, tooltip) void
        +ClearTemporaryMarker() void
        +ClearAllMarkers() void
        +DrawRoutes(routes) void
        +DrawLabeledSegments(segments) void
        +SetUIMode(isSelectionMode, isReadOnly) void
        +SelectGridRow(personName) void
        +AddOrUpdateMarker(name, lat, lng) void
        +RemoveMarker(name) void
        +RefreshMap() void
        +RefreshGrid(dataSource) void
        +UpdateStatistics(text) void
        +UpdateSelectionInfo(text) void
        +ShowMessage(message, caption) void
        +CenterMap(lat, lng) void
        +CloseView(dialogResult) void
        -OnAcceptButtonClick(sender, e) void
        -OnChangeModeButtonClick(sender, e) void
        -ResetPhotoMarkerBorders() void
        -OnFamilyMarkerClick(item, e) void
        -MapForm_KeyDown(sender, e) void
        -OnGMapControlMouseDoubleClick(sender, e) void
        -OnSelectUbication(sender, e) void
        -OnFormClosed(e) void
        -OnGMapControlMouseClick(sender, e) void
        -gMapControl1_MouseClick(sender, e) void
    }

    class MainForm {
        +GraphService graphService
        +DrawingService drawingService
        +LayoutService layoutService
        +InteractionService interactionService
        -InitializeServices() void
        -InitializeCustomComponents() void
        -TreePanel_MouseDown(sender, e) void
        -TreePanel_MouseMove(sender, e) void
        -TreePanel_MouseUp(sender, e) void
        -TreePanel_MouseWheel(sender, e) void
        -ResetView() void
        -ShowPersonDetailForm(action, nodeName) void
        -GetFormTitle() string
        -ProcessPersonDetailFormResult(detailForm) void
        -AddPersonWithData(personData) bool
        -ShowPersonDetails(nodeName) void
        -FindNodeAtPosition(position) VisualNode
        -UpdateVisualTree() void
        -TreePanel_Paint(sender, e) void
        -DrawZoomInfo(g) void
        -OpenMapVisualization() void
    }

    class PersonDetailForm {
        +string PersonName
        +string Cedula
        +double Latitude
        +double Longitude
        +DateTime FechaNacimiento
        +bool EstaVivo
        +DateTime? FechaFallecimiento
        +string PhotoPath
        +string OriginalName
        -InitializeComponent() void
        -UpdateEdadActual() void
        -CalcularEdadInterno(nacimiento, fallecimiento, vivo) int
        -ToggleFallecimientoControls(enabled) void
        -BtnSelectPhoto_Click(sender, e) void
        +SetExistingData(person) void
        -BtnSelectLocation_Click(sender, e) void
        -TxtCedula_KeyPress(sender, e) void
        -TxtName_KeyPress(sender, e) void
        -BtnOK_Click(sender, e) void
    }

    class InteractionService {
        +NodeAction CurrentAction
        +string SelectedNode
        +ResetAction() void
    }

    class FamilyMember {
        +string Name
        +double Lat
        +double Lng
    }

    FamilyGraph --> Person
    FamilyGraph --> Dictionary~string,Person~
    FamilyGraph --> LinkedList~string~
    IFamilyGraph <|.. FamilyGraph
    IValidationService <|.. GraphValidator
    GraphService --> IFamilyGraph
    GraphService --> IValidationService
    GraphValidator --> ValidationResult
    DrawingService --> GraphService
    LayoutService --> GraphService
    MapPresenter --> GraphService
    MapPresenter --> DistanceCalculation
    MapPresenter --> CalculateStatistics
    MapPresenter --> GraphPathFinder
    GraphPathFinder --> GraphService
    DrawingService --> VisualNode
    LayoutService --> VisualNode
    MainForm --> DrawingService
    MainForm --> LayoutService
    IMapView <|.. MapForm
    MapPresenter --> IMapView
    MainForm --> GraphService
    MainForm --> InteractionService
    PersonDetailForm --> Person
    CalculateStatistics --> FamilyMember
```
### Explicación de diagrama de clases

Este sistema modela una solución completa para la gestión y visualización de un árbol genealógico tanto en el aspecto de las relaciones familiares de sus miembros como en las relaciones geográficas existentes entre estos mismos. La arquitectura del sistema se organiza por medio de un núcleo sólido de datos familiares acompañados de interfaces de usuario intuitivas y relevantes para el usuario.

El sistema instaura sus bases en la capa de dominio, esta está constituida por clases como **Person** la cual se encarga de almacenar la información de cada uno de los familiares relevantes para el cálculo de distancias y el establecimiento de relaciones familiares a partir del modelado de un árbol genealógico. Esta entidad se gestiona dentro de una estructura de grafo implementada de cero en la clase **FamilyGraph**, esta actúa como el contenedor principal el cual gestiona no solo la información relevante de los familiares, sino también se encarga de manejar toda la red de relaciones parentales a través de las clases de **Dictionary** y **LinkedList** que mantiene las conexiones del árbol.

La Capa de Servicios orquesta cada una de las tareas que debe realizar el sistema através de varios componentes especializados. **GraphService** tiene la responsabilidad de gestionar las operaciones principales dentro del grafo y trabaja en conjunto con **GraphValidator** para asegurar un uso adecuado de los datos por medio de rigurosas validaciones que verifican las relaciones lógicas del sistema. Se hace uso de **ValidationResult** para lograr una estandarización de las respuestas de las operaciones de validación.

  El análisis geográfico del árbol familiar se logra por medio de servicios como **DistanceCalculation** el cual se encarga de calcular las distancias entre cada uno de los pares de familiares y luego asignar estos valores como pesos en las aristas del grafo para la aplicación de algoritmos como Djikstra por medio de la clase **GraphPathFinder** para el cáclulo de rutas entre los distintos familiares. **CalculateStatistics** trabaja en conjunto con **DistanceCalculation** para generar reportes relevantes de información para el usuario como los pares más lejanos y cercanos de familiares, procesando de manera eficiente los datos obtenidos de la estructura **FamilyMember** que optimiza el cálculo de las distancias entre los distintos miembros.

El sistema sigue el patrón de diseño MVP (Modelo-Vista-Presentador) en el módulo de mapas. En este diseño el **MapPresenter** cumple una función de  intermediario, este se encarga de coordianar los datos del árbol familiar los cuales están asociados al modelo, con la interfaz de mapas, asociado a la vista. La interfaz **IMapView** define el contrato de visualización, mientras que **MapForm** implementa dicha interfaz al manejar la visualización geográfica en el mapa. De esta forma se garantiza una separación clara y limpia entre la interfaz de usuario (IMapView) y la lógica operativa del sistema de mapas a cargo del **MapPresenter**. 

Con el fin de lograr una visualización del árbol genealógico coherente y clara para el usuario, el sistema emplea dos servicios especializados para lleavr a cabo esta tarea. En primer lugar, **LayoutService** se encarga del cálculo del posicionamiento de cada miembro dentro del grafo familiar y su reacomodo en casos de solapamiento o posicionamiento inadecuado. Por otro lado **DrawingService** participa en la rederización de los nodos con fotos y las conexiones existentes en el mapa entre los familiares utilizando la clase **Visual Node*. 

La interfaz principal **MainForm** logra integrar los componentes, mediante **InteractonService** se maneja la navegación y **PersonDetailForm** permite la edición individual de cada familiar por el usuario. El uso de interfaces como **IFamilyGraph** e **IValidationService** son clave para poder garantizar una consistencia entre la vista del árbol genealógico, al mantener de manera estable y confiable el flujo de datos del sistema.