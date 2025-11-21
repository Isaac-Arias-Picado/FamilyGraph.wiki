### Diagrama de Clases

Volver a Diagramas: [[Diagramas]] 

## Estructura de Clases

```mermaid
classDiagram
    %% ============ MODELOS DE DOMINIO ============
    class FamilyGraph {
        +Dictionary~string, Person~ people
        +Dictionary~string, LinkedList~string~~ children
        +Dictionary~string, string~ parents
        +Dictionary~string, LinkedList~string~~ relationships
        +int totalPeople
        +int totalRelationships
        
        +AddPerson(name, latitude, longitude, cedula, fechaNacimiento, estaVivo, fechaFallecimiento, photoPath)
        +AddRelationship(parent, child, setRelationships)
        +GetPerson(name) Person
        +GetChildren(person) LinkedList~string~
        +GetParents(person) LinkedList~string~
        +GetAllPeople() LinkedList~string~
        +GetPeople() LinkedList~string~
        +UpdatePersonName(oldName, newName) bool
        +GetPersonData(name) Person
        +UpdatePerson(name, latitude, longitude, cedula, fechaNacimiento, estaVivo, fechaFallecimiento, photoPath)
        +GetParent(childName) string
        +RemovePerson(name) bool
        +RemoveRelationship(parent, child) bool
        +HasPerson(name) bool
        +GetRelationshipCount() int
        +GetPeopleCount() int
        +Clear()
        +FindPeopleByLocation(latitude, longitude, radius) LinkedList~string~
    }

    class Person {
        +string Name
        +string FatherOf
        +string ChildOf
        +double Latitude
        +double Longitude
        +string PhotoPath
        +string Cedula
        +DateTime FechaNacimiento
        +DateTime? FechaFallecimiento
        +bool EstaVivo
        +int Edad
        +string LugarNacimiento
        +string Ocupacion
        +string Notas
        +DateTime FechaCreacion
        +DateTime FechaActualizacion
        
        +CalcularEdad() int
        +EstaVivoActualmente() bool
        +ValidarCedula() bool
        +ValidarEdad() bool
        +ObtenerInformacionResumida() string
        +ActualizarUbicacion(latitud, longitud)
        +ActualizarFoto(rutaFoto)
        +EsMayorDeEdad() bool
        +TieneFoto() bool
        +ObtenerCoordenadas() (double, double)
    }

    %% ============ ESTRUCTURAS DE DATOS ============
    class Dictionary~K,V~ {
        +int Count
        +int Capacity
        +LinkedList~Dictionary_KeyValuePair~ buckets
        +double LoadFactor
        
        +Add(key, value)
        +Get(key) V
        +ContainsKey(key) bool
        +Remove(key) bool
        +Keys() LinkedList~K~
        +Values() LinkedList~V~
        +Clear()
        +TryGetValue(key, value) bool
        +EnsureCapacity(capacity)
        +Rehash()
        +GetEnumerator() IEnumerator~KeyValuePair~
    }

    class LinkedList~T~ {
        +int Count
        +Node~T~ Head
        +Node~T~ Tail
        
        +Add(data)
        +Get(index) T
        +RemoveAt(index)
        +Contains(data) bool
        +ToArray() T[]
        +GetEnumerator() IEnumerator~T~
        +Clear()
        +IndexOf(data) int
        +Insert(index, data)
        +Remove(data) bool
        +CopyTo(array, index)
        +Find(predicate) T
        +FindAll(predicate) LinkedList~T~
        +ForEach(action)
    }

    %% ============ SERVICIOS DE VISUALIZACIÓN ============
    class DrawingService {
        +Dictionary~string, Image~ imageCache
        +Dictionary~string, Size~ imageSizes
        +Dictionary~string, Color~ familyColors
        +int maxImageSize
        +Font nameFont
        +Font infoFont
        +Brush textBrush
        +Pen connectionPen
        +Pen highlightPen
        
        +DrawTree(g, nodes, graphService)
        +CalculateLayout(people, graphService) List~VisualNode~
        +ClearImageCache()
        +GetNodeAtPosition(nodes, point) VisualNode
        +DetectFamilySides(nodes, graphService)
        +DrawConnections(g, nodes, graphService)
        +DrawNodes(g, nodes, graphService)
        +DrawNode(g, node, person)
        +DrawCircularImage(g, node, person)
        +CalculateLevels(nodes, graphService) Dictionary~int, List~VisualNode~~
        +AssignLevelsRecursively(node, nodes, graphService, depth, processed, currentLevel)
        +CalculateFinalPositions(nodes, levels, startX, startY, spacing, graphService)
        +OrganizeLevelPositions(levelNodes, startX, y, spacing, level)
        +CalculateDynamicSpacing(treeDepth) int
        +DrawCoupleConnections(g, pen, nodes)
        +DrawParentChildConnections(g, pen, nodes, graphService)
        +DrawCircularPlaceholder(g, node)
        +CalculateImageSize(originalSize, maxSize) Size
        +DrawNameBelowNode(g, node, name)
        +LoadAndCacheImage(path) Image
        +GetFamilyColor(familySide) Color
        +MeasureText(text, font) Size
        +DrawRoundedRectangle(g, bounds, radius) 
        +DisposeResources()
    }

    class LayoutService {
        +int HorizontalSpacing
        +int VerticalSpacing
        +int NodeWidth
        +int NodeHeight
        +int Margin
        +float DampingFactor
        +int MaxIterations
        
        +CalculateLayout(people, graphService) List~VisualNode~
        +CalculateTreeLevels(graphService, root) Dictionary~int, List~string~~
        +OptimizeLayout(nodes, graphService) List~VisualNode~
        +GetSubtreeWidth(graphService, person) float
        +LayoutSubtree(graphService, person, x, y, visualNodes) float
        +CalculateNodeDepths(graphService, person, depths, currentDepth)
        +BalanceTreeLayout(nodes, levels)
        +HandleMultipleParentsLayout(nodes, graphService)
        +CalculateInitialPositions(nodes, graphService)
        +ApplyForceDirectedLayout(nodes, graphService)
        +CalculateRepulsionForce(node1, node2) (double, double)
        +CalculateAttractionForce(node1, node2) (double, double)
        +ApplyConstraints(nodes)
        +UpdateNodePositions(nodes, forces)
        +CalculateTotalEnergy(nodes) double
        +FindRootPerson(graphService) string
        +GetTreeDepth(graphService, person) int
        +CountDescendants(graphService, person) int
    }

    class VisualNode {
        +string Name
        +int X
        +int Y
        +int Width
        +int Height
        +Color Color
        +Size Size
        +Image CachedImage
        +int Level
        +string Side
        +bool IsSelected
        +bool IsHighlighted
        +float ForceX
        +float ForceY
        +float VelocityX
        +float VelocityY
        +Rectangle Bounds
        +Point Center
        
        +GetBounds() Rectangle
        +GetCenter() Point
        +Contains(point) bool
        +DisposeImage()
        +UpdatePosition(newX, newY)
        +ApplyForce(fx, fy)
        +UpdateVelocity()
        +ResetForces()
        +IntersectsWith(other) bool
        +CalculateDistanceTo(other) double
        +MoveTo(x, y)
        +Resize(width, height)
        +SetSelected(selected)
        +SetHighlighted(highlighted)
        +Clone() VisualNode
    }

    %% ============ SERVICIO PRINCIPAL ============
    class GraphService {
        +IFamilyGraph familyGraph
        +IValidationService validator
        +Dictionary~string, DateTime~ lastUpdates
        +LinkedList~string~ updateHistory
        +int maxHistorySize
        
        +AddPerson(name, latitude, longitude, cedula, fechaNacimiento, estaVivo, fechaFallecimiento, photoPath) bool
        +AddRelationship(parent, child) bool
        +AddSibling(existingSibling, newSibling) bool
        +GetChildren(personName) LinkedList~string~
        +GetParents(personName) LinkedList~string~
        +GetSiblings(personName) LinkedList~string~
        +GetPersonData(name) Person
        +GetAllPeople() LinkedList~string~
        +GetParent(personName) string
        +UpdatePersonName(oldName, newName) bool
        +ValidateAddRoot(personName) ValidationResult
        +ValidateAddSuccessor(parentName, successorName) ValidationResult
        +ValidateAddSibling(siblingName, newSiblingName) ValidationResult
        +ValidateAddPredecessor(childName, predecessorName) ValidationResult
        +RemovePerson(name) bool
        +RemoveRelationship(parent, child) bool
        +FindPeopleByName(pattern) LinkedList~string~
        +GetFamilyMembers(personName) LinkedList~string~
        +GetAncestors(personName) LinkedList~string~
        +GetDescendants(personName) LinkedList~string~
        +GetCousins(personName) LinkedList~string~
        +CalculateFamilyStatistics() Dictionary~string, int~
        +ExportToJson() string
        +ImportFromJson(jsonData) bool
        +GetUpdateHistory() LinkedList~string~
        +ClearHistory()
        +BackupData() bool
        +RestoreData() bool
    }

    %% ============ SERVICIOS ADICIONALES ============
    class GraphValidator {
        +IFamilyGraph familyGraph
        +Dictionary~string, string~ errorMessages
        +List~string~ validationRules
        
        +CanAddRoot(personName) ValidationResult
        +CanAddSuccessor(parentName, successorName) ValidationResult
        +CanAddSibling(siblingName, newSiblingName) ValidationResult
        +CanAddPredecessor(childName, predecessorName) ValidationResult
        +ValidatePersonName(name) ValidationResult
        +CanAddRelationship(parentName, childName) ValidationResult
        +ValidatePersonData(cedula, fechaNacimiento, estaVivo, fechaFallecimiento) ValidationResult
        +ValidateGeographicData(latitude, longitude) ValidationResult
        +ValidatePhotoPath(path) ValidationResult
        +ValidateAge(fechaNacimiento, fechaFallecimiento) ValidationResult
        +CheckForCircularRelationship(parent, child) ValidationResult
        +ValidateFamilyStructure() ValidationResult
        +GetValidationRules() List~string~
        +AddCustomRule(rule)
        +ClearCustomRules()
        +SetErrorMessages(messages)
        +GetErrorMessages() Dictionary~string, string~
    }

    class ValidationResult {
        +bool IsValid
        +string Message
        +string ErrorCode
        +List~string~ Errors
        +Dictionary~string, object~ AdditionalData
        +DateTime Timestamp
        
        +Valid() ValidationResult
        +Invalid(message) ValidationResult
        +InvalidWithCode(message, errorCode) ValidationResult
        +AddError(error) void
        +AddErrors(errors) void
        +HasErrors() bool
        +GetErrorCount() int
        +ClearErrors()
        +MergeWith(other) ValidationResult
        +ToDictionary() Dictionary~string, object~
        +FromDictionary(data) ValidationResult
        +ToString() string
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

    class InteractionService {
        +NodeAction CurrentAction
        +string SelectedNode
        +Dictionary~string, object~ contextData
        +Stack~NodeAction~ actionHistory
        +int maxHistorySize
        
        +ResetAction()
        +SetCurrentAction(action)
        +GetSelectedNode() string
        +SetSelectedNode(nodeName)
        +IsActionPending() bool
        +ClearSelection()
        +GetCurrentAction() NodeAction
        +PushAction(action)
        +PopAction() NodeAction
        +GetActionHistory() Stack~NodeAction~
        +ClearHistory()
        +CanUndo() bool
        +CanRedo() bool
        +Undo() NodeAction
        +Redo() NodeAction
        +SetContextData(key, value)
        +GetContextData(key) object
        +ClearContextData()
        +HasContextData(key) bool
    }

    %% ============ INTERFACES ============
    class IFamilyGraph {
        <<interface>>
        +AddPerson(name, latitude, longitude, cedula, fechaNacimiento, estaVivo, fechaFallecimiento, photoPath)
        +AddRelationship(parent, child, setRelationships)
        +GetPerson(name) Person
        +GetPersonData(name) Person
        +GetChildren(person) LinkedList~string~
        +GetParent(childName) string
        +GetParents(person) LinkedList~string~
        +GetPeople() LinkedList~string~
        +GetAllPeople() LinkedList~string~
        +UpdatePersonName(oldName, newName) bool
        +UpdatePerson(name, latitude, longitude, cedula, fechaNacimiento, estaVivo, fechaFallecimiento, photoPath)
        +RemovePerson(name) bool
        +RemoveRelationship(parent, child) bool
        +HasPerson(name) bool
        +Clear()
    }

    class IMapView {
        <<interface>>
        +string Description
        +double Latitude
        +double Longitude
        +double SelectedLatitude
        +double SelectedLongitude
        
        +AddMarker(name, lat, lng)
        +RemoveMarker(name)
        +DrawRoutes(routes)
        +CenterMap(lat, lng)
        +UpdateStatistics(text)
        +RefreshMap()
        +RefreshGrid(dataSource)
        +ShowMessage(message, caption)
        +LoadMembersFromGraph(people)
        +SetReadOnlyVisualization(readOnly)
        +AddOrUpdateMarker(name, lat, lng)
        +SetModeVisualization()
        +ClearAllMarkers()
        +HighlightMember(name)
        +GetVisibleBounds() (PointLatLng, PointLatLng)
        +ZoomToBounds(northEast, southWest)
        +GetCurrentZoom() double
        +SetZoom(level)
    }

    class IValidationService {
        <<interface>>
        +CanAddRoot(personName) ValidationResult
        +CanAddSuccessor(parentName, successorName) ValidationResult
        +CanAddSibling(siblingName, newSiblingName) ValidationResult
        +CanAddPredecessor(childName, predecessorName) ValidationResult
        +ValidatePersonName(name) ValidationResult
        +CanAddRelationship(parentName, childName) ValidationResult
        +ValidatePersonData(cedula, fechaNacimiento, estaVivo, fechaFallecimiento) ValidationResult
        +ValidateGeographicData(latitude, longitude) ValidationResult
        +ValidatePhotoPath(path) ValidationResult
        +CheckForCircularRelationship(parent, child) ValidationResult
    }

    %% ============ MVP MAPAS ============
    class MapPresenter {
        +IMapView view
        +GraphService graphService
        +DistanceCalculation distanceCalculator
        +CalculateStatistics statisticsCalculator
        +List~string~ selectedMembers
        +Dictionary~string, object~ presentationState
        
        +AddMember()
        +DeleteMember(name)
        +SelectMemberByName(name, centerMap)
        +CalculateAndShowRoutes(originName)
        +HandleMapDoubleClick(lat, lng)
        +UpdateStatistics()
        +LoadMembers(people)
        +CalculateDistances()
        +GenerateOptimalRoutes()
        +UpdateMapVisualization()
        +ClearSelection()
        +GetSelectedMembers() List~string~
        +SetSelectedMembers(members)
        +CalculateRouteStatistics() Dictionary~string, double~
        +ExportRouteData() string
        +ImportRouteData(data) bool
        +GetPresentationState() Dictionary~string, object~
        +SetPresentationState(state)
        +ResetPresentation()
        +CanPerformAction(action) bool
        +ValidateMapState() bool
    }

    class MapForm {
        +double SelectedLatitude
        +double SelectedLongitude
        +string Description
        +double Latitude
        +double Longitude
        +List~GMapMarker~ markers
        +GMapControl gMapControl
        +DataGridView membersGrid
        +TextBox statisticsTextBox
        +Button acceptButton
        +Button changeModeButton
        +bool isReadOnly
        +bool isSelectionMode
        +Dictionary~string, GMapMarker~ markerDictionary
        +List~List~PointLatLng~~ currentRoutes
        +string currentStatistics
        
        +AddMarker(name, lat, lng)
        +RemoveMarker(name)
        +DrawRoutes(routes)
        +CenterMap(lat, lng)
        +UpdateStatistics(text)
        +LoadMembersFromGraph(people)
        +SetReadOnlyVisualization(readOnly)
        +RefreshMap()
        +ShowMessage(message, caption)
        +RefreshGrid(dataSource)
        +AddOrUpdateMarker(name, lat, lng)
        +SetModeVisualization()
        +ClearAllMarkers()
        +HighlightMember(name)
        +MapForm_Load(sender, e)
        +LocationSelection()
        +FamilyVisualization()
        +Acceptbtn_Click(sender, e)
        +ChangeModebtn_Click(sender, e)
        +MapForm_KeyDown(sender, e)
        +gMapControl1_MouseClick(sender, e)
        +gMapControl1_MouseDoubleClick(sender, e)
        +FamilyMarker_Click(clickedMarker, e)
        +SelectUbication(sender, e)
        +LayoutReturnButton()
        +MapForm_Resize(sender, e)
        +GetCircularPhoto(path) Bitmap
        +OnFormClosed(e)
        +Dispose(disposing)
        +InitializeComponent()
        +GetMarkerByName(name) GMapMarker
        +ClearRoutes()
        +ZoomToAllMarkers()
        +GetCurrentMapBounds() (PointLatLng, PointLatLng)
        +ExportMapImage() Image
        +PrintMap()
    }

    %% ============ FORMULARIOS ============
    class MainForm {
        +GraphService graphService
        +DrawingService drawingService
        +LayoutService layoutService
        +InteractionService interactionService
        +Panel treePanel
        +Timer refreshTimer
        +float zoomLevel
        +Point panOffset
        +bool isPanning
        +Point lastMousePosition
        +List~VisualNode~ currentNodes
        +VisualNode selectedNode
        +Dictionary~string, VisualNode~ nodeDictionary
        +Size formSize
        +Color backgroundColor
        +Font defaultFont
        
        +InitializeServices()
        +UpdateVisualTree()
        +OpenMapVisualization()
        +ShowPersonDetailForm(action, nodeName)
        +AddPersonWithData(personData) bool
        +ShowPersonDetails(nodeName)
        +ProcessPersonDetailFormResult(detailForm)
        +ResetView()
        +TreePanel_Paint(sender, e)
        +FindNodeAtPosition(position) VisualNode
        +DrawZoomInfo(g)
        +InitializeCustomComponents()
        +TreePanel_MouseDown(sender, e)
        +TreePanel_MouseMove(sender, e)
        +TreePanel_MouseUp(sender, e)
        +TreePanel_MouseWheel(sender, e)
        +GetFormTitle() string
        +HandleNodeSelection(node)
        +RefreshTreeDisplay()
        +ApplyTreeLayout()
        +ZoomIn()
        +ZoomOut()
        +ResetZoom()
        +PanTo(x, y)
        +CenterOnNode(node)
        +Dispose(disposing)
        +OnLoad(e)
        +OnResize(e)
        +SaveTreeLayout() string
        +LoadTreeLayout(layoutData) bool
        +ExportTreeImage() Image
        +PrintTree()
        +FindPersonByName(name) VisualNode
        +HighlightFamilyBranch(node)
        +ClearHighlights()
        +GetTreeStatistics() Dictionary~string, int~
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
        +TextBox nameTextBox
        +TextBox cedulaTextBox
        +DateTimePicker birthDatePicker
        +CheckBox aliveCheckBox
        +DateTimePicker deathDatePicker
        +PictureBox photoPictureBox
        +Button selectPhotoButton
        +Button selectLocationButton
        +Button okButton
        +Button cancelButton
        +bool isEditMode
        +Image currentPhoto
        +bool locationSelected
        
        +SetExistingData(person)
        +SetLocation(lat, lng)
        +CalcularEdad() int
        +ValidateInputs() bool
        +LoadPersonPhoto(path)
        +ObtenerResumen() string
        +ClearForm()
        +SetEditMode(isEdit)
        +ToggleFallecimientoControls(enabled)
        +UpdateEdadActual()
        +InitializeComponent()
        +BtnSelectPhoto_Click(sender, e)
        +BtnSelectLocation_Click(sender, e)
        +TxtCedula_KeyPress(sender, e)
        +TxtName_KeyPress(sender, e)
        +BtnOK_Click(sender, e)
        +BtnCancel_Click(sender, e)
        +AliveCheckBox_CheckedChanged(sender, e)
        +BirthDatePicker_ValueChanged(sender, e)
        +DeathDatePicker_ValueChanged(sender, e)
        +OnLoad(e)
        +Dispose(disposing)
        +ValidateCedulaFormat() bool
        +ValidateNameFormat() bool
        +ValidateDateLogic() bool
        +ShowValidationErrors() bool
        +GetFormData() Dictionary~string, object~
        +SetFormData(data) bool
    }

    %% ============ RELACIONES ARQUITECTÓNICAS ============
    IFamilyGraph <|.. FamilyGraph
    IMapView <|.. MapForm
    IValidationService <|.. GraphValidator

    MainForm --> GraphService
    MainForm --> DrawingService
    MainForm --> LayoutService
    MainForm --> InteractionService
    MainForm --> MapForm
    MainForm --> PersonDetailForm
    
    GraphService --> IFamilyGraph
    GraphService --> IValidationService
    
    FamilyGraph --> Dictionary~string,Person~
    FamilyGraph --> LinkedList~string~
    FamilyGraph --> Person
    
    DrawingService --> GraphService
    DrawingService --> VisualNode
    
    LayoutService --> GraphService
    LayoutService --> VisualNode
    
    MapPresenter --> IMapView
    MapPresenter --> GraphService
    MapPresenter --> DistanceCalculation
    MapPresenter --> CalculateStatistics
    
    GraphValidator --> ValidationResult
    
    PersonDetailForm --> Person