### Diagrama de Clases

Volver a Diagramas: [[Diagramas]] 

## Estructura de Clases

```mermaid
classDiagram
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

    class MapaForm {
        +CargarMapa()
        +AgregarMarcador()
        +MostrarDistancias()
    }

    class MapaService {
        +ObtenerMarcadores()
        +CalcularDistanciaEntre()
    }

    class CalculadorDistancias {
        +CalcularDistancia()
        +ObtenerParMasCercano()
    }

    GraphService --> Graph
    GraphValidator --> GraphService
    Graph --> Dictionary
    Graph --> LinkedList
    Dictionary --> LinkedList
    LinkedList --> Node
    MapaForm --> MapaService
    MapaService --> GraphService
    MapaService --> CalculadorDistancias
    Graph --> Person
    GraphValidator --> ValidationResult
