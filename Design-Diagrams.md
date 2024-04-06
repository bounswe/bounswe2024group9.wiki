This page will hold our design diagrams and ideas. Enjoy!

The link to our work in progress is [here](https://hackmd.io/YdheLxICRxKK9ObnAn2L2g).

# 1. Search Result Diagrams

## 1.1 Search Results Class Diagrams

### 1.1.1
_by Kristina_

```mermaid
classDiagram
    class User {
        +search(query:string)
        +view_all_results():WikiResult[], Route[]
    }
    class HomePage {
        +search(query: string)
    }
    class ResultPage {
        +displayResults(result: WikiResult[])
        +displayDetails(result:WikiResult)
        +displayRelatedRoutes(result:Route[])
    }
    class WikiResult {
        -name: string
        -description: string
        -historicalMeaning: string
        -artists: string[]
        -period: string
        -coordinates: string
        +getName(): string
        +getDescription(): string
        +getHistoricalMeaning(): string
        +getArtists(): string[]
        +getPeriod(): string
        +getCoordinates(): string
    }
    class PrivateDatabase {
        +fetchRelatedRoutes(): Route
    }
    class WikidataAPI {
        +search(query: string): WikiResult[]
        +getDetails(WikiResult): WikiResult
    }
    class SearchController {
        -wikidataAPI: WikidataAPI
        -privateDatabase: PrivateDatabase
        +search(query: string): WikiResult[]
        +getDetails(result: WikiResult): WikiResult
    }
    class ResultController {
        -wikidataAPI: WikidataAPI
        -privateDatabase: PrivateDatabase
        +fetchResults(results: WikiResult[])
        +fetchResultDetails(result: WikiResult)
        +fetchRelatedRoutes(results: Route[])
    }
     class Route {
        -title: string
        -description: string
        -photos: string[]
        -rating: number
        -likes: number
        -comments: string[]
        -saves: number
        -nodes: string[]
        -mapView: string
        +getTitle(): string
        +getDescription(): string
        +getPhotos(): string[]
        +getRating(): number
        +getLikes(): number
        +getComments(): string[]
        +getSaves(): number
        +getNodes(): string[]
        +getMapView(): string
    }

    HomePage -- SearchController: contains_controller
    ResultPage -- ResultController: contains_controller
    SearchController --> WikidataAPI : provides_query_to
    ResultController --> WikidataAPI : fetch_results
    SearchController --> PrivateDatabase : searches_for_related_routes
    ResultController --> PrivateDatabase : retrieves_related_routes
    WikidataAPI --> WikiResult : contains details
    PrivateDatabase --> Route : contains details
    User --> HomePage : searches
    User --> ResultPage: views results

```
## 1.2 Search Results Use Case Diagrams
### 1.2.1
_by Kristina_


```mermaid
  flowchart 
  User --> InitiateSearch;
    InitiateSearch --> RetrieveSearchResults;
    RetrieveSearchResults -. "include" .-> DisplaySearchResults;
    DisplaySearchResults --> ViewDetails;

    ViewDetails-. "extend" .->  Save;
    ViewDetails-. "extend" .->  Like;
    ViewDetails-. "extend" .->  Comment;
    ViewDetails-. "extend" .->  Reroute;

    ViewDetails -. "extend" .-> ViewRelatedResults;
    ViewRelatedResults --> RetrieveSearchResults;

```

## 1.3 Sequence Diagrams
### 1.3.1
_By Kristina_

```mermaid
sequenceDiagram
    participant User
    participant SearchController
    participant Database
    participant WikidataAPI
    participant ResultController
    participant ResultPage

    User->>SearchController: search(query)
    SearchController->>SearchController: search(query)


    par SearchDatabase
        SearchController->>Database: search(query)
        Database->>Database: search(query)
        Database-->>Database: RouteResults
            Database->>ResultController: fetchRelatedRoutes(RouteResults)

        
    end

    par SearchWikidata
        SearchController->>WikidataAPI: search(query)
        WikidataAPI->>WikidataAPI: search(query)
        WikidataAPI-->>WikidataAPI: WikiResults
        WikidataAPI->>ResultController: fetchResults(WikiResults)
    end


    ResultController->>ResultPage: displayResults(WikiResults), displayRelatedRoutes(RouteResults)
    
    ResultPage-->>User: status

    User->>ResultPage: view_all_results
    ResultPage-->>User: displayed results


```
  