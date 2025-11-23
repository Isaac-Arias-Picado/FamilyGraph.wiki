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
        +AddPerson(name, latitude, longitude, cedula, fechaNacimiento, estaVivo, fechaFallecimiento, photoPath)
        +AddRelationship(parent, child)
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
        +Add(key, value)
        +Get(key) V
        +ContainsKey(key) bool
        +Keys() LinkedList~K~
        +Remove(key) bool
    }

    class LinkedList~T~ {
        +int Count
        +Add(data)
        +Get(index) T
        +RemoveAt(index)
        +Contains(data) bool
        +GetEnumerator() IEnumerator~T~
    }

    class GraphPathFinder {
        +Dijkstra(graphService, source, treatAsUndirected, useCompleteGraph) (Dictionary~string, double~, Dictionary~string, string~)
        -Enqueue(pq, key, node)
        -TryDequeueMin(pq, minKey, node) bool
        -ContainsIgnoreCase(list, value) bool
    }

    class IFamilyGraph {
        <<interface>>
        +AddPerson(name, latitude, longitude, cedula, fechaNacimiento, estaVivo, fechaFallecimiento, photoPath)
        +AddRelationship(parent, child)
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
        +double SelectedLatitude
        +double SelectedLongitude
        +AddPhotoMarker(name, lat, lng, tooltip, photo)
        +AddStandardMarker(name, lat, lng, tooltip)
        +AddTemporaryMarker(lat, lng, tooltip)
        +ClearTemporaryMarker()
        +ClearAllMarkers()
        +DrawRoutes(routes)
        +CenterMap(lat, lng)
        +UpdateStatistics(text)
        +RefreshMap()
        +RefreshGrid(dataSource)
        +ShowMessage(message, caption)
        +SelectGridRow(personName)
        +UpdateSelectionInfo(text)
        +SetUIMode(isSelectionMode, isReadOnly)
        +AddOrUpdateMarker(name, lat, lng)
        +RemoveMarker(name)
        +CloseView(dialogResult)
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
        +double EarthRadiusKm
        +double EarthRadiusMiles
        +Dictionary~string, double~ unitConversions
        +CalculateDistance(point1, point2) double
        +CalculateDistance(lat1, lng1, lat2, lng2) double
        +CalculateTotalRouteDistance(route) double
        +ConvertToKilometers(miles) double
        +ConvertToMiles(kilometers) double
        +IsWithinRadius(point1, point2, radius) bool
        +CalculateBoundingBox(center, radius) (PointLatLng, PointLatLng)
        +CalculateMidpoint(point1, point2) PointLatLng
        +CalculateBearing(point1, point2) double
        +CalculateDestinationPoint(start, bearing, distance) PointLatLng
        +CalculateArea(points) double
        +ConvertToMeters(kilometers) double
        +ConvertToFeet(meters) double
    }

    class CalculateStatistics {
        +Dictionary~string, int~ distanceCategories
        +int sampleSize
        +double confidenceLevel
        +FindFurthestPair(members) (string, string, double)
        +FindClosestPair(members) (string, string, double)
        +CalculateAverageDistance(members) double
        +CalculateTotalDistance(members) double
        +GetDistanceDistribution(members) Dictionary~double, int~
        +CalculateMedianDistance(members) double
        +CalculateStandardDeviation(members) double
        +CalculateVariance(members) double
        +FindGeographicCenter(members) (double, double)
        +CalculateDensity(members, area) double
        +GetDistancePercentiles(members) Dictionary~string, double~
        +CalculateCorrelation(members1, members2) double
        +PerformHypothesisTest(members1, members2) bool
        +CalculateConfidenceInterval(members) (double, double)
        +GenerateStatisticsReport(members) string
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
        +DrawTree(g, nodes, graphService)
        +ClearImageCache()
        +DetectCouples(nodes, graphService)
        +DrawConnections(g, nodes, graphService)
        +DrawCoupleConnections(g, pen, nodes)
        +DrawParentChildConnections(g, pen, nodes, graphService)
        +DrawNodes(g, nodes, graphService)
        +DrawNode(g, node, person)
        +DrawCircularImage(g, node, person)
        +DrawCircularPlaceholder(g, node)
        +CalculateImageSize(original, max) Size
        +DrawNameBelowNode(g, node, name)
    }

    class LayoutService {
        +CalculateLayout(people, graphService) List~VisualNode~
        +BuildLayout(people, graphService) List~VisualNode~
        +CalculateLevels(nodes, graphService) Dictionary~int, List~VisualNode~~
        +AssignLevelsRecursively(node, nodes, graphService, depth, processed, currentLevel)
        +DetectCouples(nodes, graphService, couples)
        +CalculateNodePositions(nodes, levels, graphService, couples)
        +CalculateDynamicSpacing(treeDepth) int
    }

    class MapPresenter {
        +IMapView view
        +GraphService graphService
        +DistanceCalculation distanceCalculator
        +CalculateStatistics statisticsCalculator
        +GraphPathFinder graphPathFinder
        +SetMode(isSelectionMode)
        +OnMapRightClicked(sender, e)
        +OnViewLoaded(sender, e)
        +OnAcceptButtonClicked(sender, e)
        +OnReturnButtonClicked(sender, e)
        +OnMapDoubleClicked(sender, point)
        +OnMarkerClicked(sender, markerId)
        +OnGridCellClicked(sender, personName)
        +OnEscapeKeyPressed(sender, e)
        +UpdateSelectionDetails(person)
        +LoadDataAndRefreshView()
        +GetCircularPhoto(path) Bitmap
        +UpdateStatistics()
        +AddOrUpdateMarker(name, lat, lng)
        +RemoveMarker(name)
        +Dispose()
    }

    class MapForm {
        +double SelectedLatitude
        +double SelectedLongitude
        +string Description
        +double Latitude
        +double Longitude
        +MapForm_Load(sender, e)
        +AddPhotoMarker(name, lat, lng, tooltip, photo)
        +AddStandardMarker(name, lat, lng, tooltip)
        +AddTemporaryMarker(lat, lng)
        +AddTemporaryMarker(lat, lng, tooltip)
        +ClearTemporaryMarker()
        +ClearAllMarkers()
        +DrawRoutes(routes)
        +SetUIMode(isSelectionMode, isReadOnly)
        +SelectGridRow(personName)
        +AddOrUpdateMarker(name, lat, lng)
        +RemoveMarker(name)
        +RefreshMap()
        +RefreshGrid(dataSource)
        +UpdateStatistics(text)
        +UpdateSelectionInfo(text)
        +ShowMessage(message, caption)
        +CenterMap(lat, lng)
        +CloseView(dialogResult)
        +OnAcceptButtonClick(sender, e)
        +OnChangeModeButtonClick(sender, e)
        +OnFamilyMarkerClick(item, e)
        +OnGMapControlMouseDoubleClick(sender, e)
        +OnSelectUbication(sender, e)
        +OnFormClosed(e)
        +MapForm_KeyDown(sender, e)
        +OnGMapControlMouseClick(sender, e)
        +gMapControl1_MouseClick(sender, e)
        +Dispose(disposing)
        +InitializeComponent()
    }

    class MainForm {
        +GraphService graphService
        +DrawingService drawingService
        +LayoutService layoutService
        +InteractionService interactionService
        +InitializeServices()
        +InitializeCustomComponents()
        +TreePanel_MouseDown(sender, e)
        +TreePanel_MouseMove(sender, e)
        +TreePanel_MouseUp(sender, e)
        +TreePanel_MouseWheel(sender, e)
        +ResetView()
        +ShowPersonDetailForm(action, nodeName)
        +GetFormTitle()
        +ProcessPersonDetailFormResult(detailForm)
        +AddPersonWithData(personData) bool
        +ShowPersonDetails(nodeName)
        +FindNodeAtPosition(position) VisualNode
        +UpdateVisualTree()
        +TreePanel_Paint(sender, e)
        +DrawZoomInfo(g)
        +OpenMapVisualization()
        +Dispose(disposing)
        +InitializeComponent()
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
        +InitializeComponent()
        +UpdateEdadActual()
        +CalcularEdacInterno(nacimiento, fallecimiento, vivo) int
        +ToggleFallecimientoControls(enabled)
        +BtnSelectPhoto_Click(sender, e)
        +SetExistingData(person)
        +BtnSelectLocation_Click(sender, e)
        +TxtCedula_KeyPress(sender, e)
        +TxtName_KeyPress(sender, e)
        +SetLocation(lat, lng)
        +BtnOK_Click(sender, e)
        +ObtenerResumen() string
    }

    class InteractionService {
        +NodeAction CurrentAction
        +string SelectedNode
        +ResetAction()
    }

    class FamilyMember {
        + string Name
        + double Lat
        + double Lng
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