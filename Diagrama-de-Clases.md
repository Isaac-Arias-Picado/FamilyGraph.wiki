### Diagrama de Clases

Volver a Diagramas: [[Diagramas]] 

## Estructura de Clases

```mermaid
classDiagram
    class MapForm {
        -GMarkerGoogle marker
        -GMapOverlay markersOverlay
        -GMapOverlay routesOverlay
        -GMapOverlay tempOverlay
        -DataTable dt
        -int selectedrow
        -double InitialLat
        -double InitialLng
        -bool modeSelection
        +MapForm()
        +MapForm_Load()
        +InitializeDataTable()
        +InitializeMap()
        +InitializeOverlays()
        +ConnectEvents()
        +LocationSelection()
        +FamilyVisualization()
        +UpdateStatistics()
        +CreateFamilyMarker(string name, double lat, double lng)
        +FamilyMarker_Click(GMapMarker clickedMarker, MouseEventArgs e)
        +SelectUbication(object sender, DataGridViewCellMouseEventArgs e)
        +gMapControl1_MouseDoubleClick(object sender, MouseEventArgs e)
        +MapForm_KeyDown(object sender, KeyEventArgs e)
        +gMapControl1_MouseClick(object sender, MouseEventArgs e)
        +Addbtn_Click(object sender, EventArgs e)
        +Deletebtn_Click(object sender, EventArgs e)
        +ChangeModebtn_Click(object sender, EventArgs e)
        +Acceptbtn_Click(object sender, EventArgs e)
    }

    class Graph {
        -Dictionary~string, Person~ _people
        -Dictionary~string, LinkedList~string~~ _adjacencyList
        +AddPerson(string name, double latitude, double longitude)
        +AddRelationship(string parent, string child, bool setRelationships)
        +GetPerson(string name) Person
        +GetChildren(string person) LinkedList~string~
        +GetPeople() LinkedList~string~
    }

    class Person {
        +string Name
        +string ChildOf
        +string FatherOf
        +double Latitude
        +double Longitude
        +Person(string name, double lat, double lon)
    }

    class GraphService {
        -Graph _graph
        +AddPerson(string name, double lat, double lon)
        +AddRelationship(string parent, string child)
        +GetPersonData(string name) Person
        +GetAllPeople() LinkedList~string~
        +GetChildren(string name) LinkedList~string~
    }

    class GraphValidator {
        -GraphService _graphService
        +CanAddRoot(string personName) ValidationResult
        +CanAddPredecessor(string childName, string predecessorName) ValidationResult
        +CanAddSuccessor(string parentName, string successorName) ValidationResult
        +CanAddRelationship(string parentName, string childName) ValidationResult
        +ValidatePersonName(string name) ValidationResult
    }

    class ValidationResult {
        +bool IsValid
        +string Message
        +Valid() ValidationResult
        +Invalid(string message) ValidationResult
    }

    class CalculateStatistics {
        +FindFurthestPair(DataTable familyMembers) (string, string, double)
        +FindClosestPair(DataTable familyMembers) (string, string, double)
        +CalculateAverageDistance(DataTable familyMembers) double
        +CalculateDistancesFromMember(string memberName, DataTable familyMembers) Dictionary~string, double~
    }

    class DistanceCalculation {
        -double EarthRadius
        +CalculateDistance(PointLatLng point1, PointLatLng point2) double
    }

    class Dictionary {
        -LinkedList[] _buckets
        -int _capacity
        -int _count
        +Add(K key, V value)
        +Get(K key) V
        +ContainsKey(K key) bool
        +Keys() LinkedList~K~
        +V this[K key]
    }

    class LinkedList {
        -Node~T~ _head
        -int _count
        +Add(T data)
        +Get(int index) T
        +RemoveAt(int index)
        +int Count
        +T[] ToArray()
    }

    class Node {
        +T Data
        +Node~T~ Next
        +Node(T data)
    }

    MapForm --> CalculateStatistics
    MapForm --> DistanceCalculation
    MapForm --> GraphService
    
    GraphService --> Graph
    GraphValidator --> GraphService
    Graph --> Dictionary
    Graph --> LinkedList
    Graph --> Person
    
    Dictionary --> LinkedList
    LinkedList --> Node
    
    CalculateStatistics --> DistanceCalculation
    GraphValidator --> ValidationResult