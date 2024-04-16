This page will hold our design diagrams and ideas. Enjoy!

The link to our work in progress is [here](https://hackmd.io/YdheLxICRxKK9ObnAn2L2g).

# 1. Class Diagrams

_by Halil, Kristina, Eray, Mutti, Berkay, Yigit Kaan, Ozgur, Ceylin, Taha, Emin_

```mermaid
classDiagram
    class User {
        +search(query:string)
        +view_all_results():WikiResult[], Route[]
    }
    class HomePage {
        +search(query: string)
    }
    class FeedPage {
        +displayFeed(routes: Route[])
    }
    class UserPage{
        -userFollows: UserFollows
        -Profile: ProfileController
        +displayProfile(user: User)
        +displayProfilePic(user: User)
        +displayFollowing(user: User)
        +displayFollowers(user: User)
        
    }
    class ResultPage {
        +displayResults(result: WikiResult[])
        +displayDetails(result:WikiResult)
        +displayRelatedRoutes(result:Route[])
    }
    class RouteCreationPage{
        +displayOnSidebar(result: WikiResult[])
        +displayOnMap(result: WikiResult[])
        
    }
    
    class RouteDetailsPage{
        -Route: RouteDetailsController
        +displayProfilePic(user: User)
        +displayWikiData(result: WikiResult[])
        +displayTitle(route: Route)
        +displayDescription(route: Route)
        +displayPhotos(route: Route)
        +displayRating(route: Route)
        +displayLikes(route: Route)
        +displayComments(route: Route)
        +displayMapView(route: Route)
        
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
        -userData:UserData
        -route:Route
        +fetchRelatedRoutes(): Route
        +fetchFollowers(): User[]
        +fetchFollowing(): User[]
        +fetchProfileData(user:User): String[][]
        +updateTable(table: String, value: String)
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
    class ProfileController {
        -visibility: Boolean
        +updateProfilePicture(img: Image)
        +followUser(userToFollow: User)
        +unfollowUser(userToUnfollow: User)
        +getFeed(user: User): Route[]
        +changeVisibility(user: User)
        
    }
    class FeedController {
        -privateDatabase: PrivateDatabase
        -userFollows: UserFollows
        +fetchFeed(user: User): Route[]
    }
    class RouteCreationController {
        -privateDatabase: PrivateDatabase 
        +search(query: string):WikiResult
        +addPOI(result: WikiResult)
        +addDescription(description: string)
        +saveRoute(route: Route)
        
    }
    
    class RouteDetailsController {
        -wikidataAPI: WikidataAPI
        -privateDatabase: PrivateDatabase
        +search(query: string):WikiResult
        +rateRoute(route: Route)
        +likeRoute(route: Route)
        +commentRoute(route: Route)
        +saveRoute(route: Route)
        +shareRoute(route: Route)
        +updateRoute(route: Route)
    }
            
    
    class UserFollows {
        -database: PrivateDatabase
        +getFollowing(user: User): User[]
        +getFollowers(user: User): User[]
    }
    class Node{
        -name: string
        -node_id: int
        -photo: string
    }
     class Route {
        -route_id: int
        -title: string
        -description: string
        -photos: string[]
        -rating: number
        -likes: number
        -comments: string[]
        -saves: number
        -nodes: Node[]
        -duration: int[]
        -duration_between: int[]
        -mapView: string
        +getTitle(): string
        +getDescription(): string
        +getPhotos(): string[]
        +getRating(): number
        +getLikes(): number
        +getComments(): string[]
        +getSaves(): number
        +getNodes(): Node[]
        +getMapView(): string
    }
    
    class UserData {
        -user_id: int
        -username: string
        -password: string
        -name: string
        -profilePicture: Image
        -Routes: Route[]
        -Followers: User[]
        -Following: User[]
        +getUserId() : int
        +getUsername() : string
        +getPassword() : string
        +getName() : string
        +getRoutes() : Route[]
        +setUsername(username: String)
        +setPassword(password: String)
        +setName(name: String)
    }
    
    class LoginPage {
        +displayLoginPage()
    }
    class SignupPage {
        +displaySignupPage()
    }
    
    class AuthenticationController {
        -privateDatabase: PrivateDatabase
        -rememberMe: boolean
        +login(username: String, password: String): boolean 
        +signup(username: String, email: String, password: String): boolean 
        +forgotPassword(email: String): boolean 
        +setRememberMe(enabled: boolean): void
        +isRememberMeEnabled(): rememberMe
    }

    class GmailAuthenticationController {
        -privateDatabase: PrivateDatabase
        -gmailToken: String
        -isGmailTokenValid(gmailToken: String): boolean
        +signInWithGmail(gmailToken: String): boolean 
    }
    
    class LoginController {
        -authenticationController: AuthenticationController
        -gmailAuthenticationController: GmailAuthenticationController
    }
    
    class SignupController {
        -authenticationController: AuthenticationController
        -isCredentialsValid(username: String, password: String): boolean
        -gmailAuthenticationController: GmailAuthenticationController
    }

    
    
    User --> LoginPage : displays_login_page
    User --> SignupPage : displays_signup_page
    User --> HomePage : searches
    User --> ResultPage: views results
    User --> UserPage : views_profile
    User --> FeedPage : views_feed
    User --> RouteCreationPage : creates_route
    User --> RouteDetailsPage : views_route
    
    UserPage -- ProfileController : take_action
    FeedPage -- FeedController : contains_controller
    HomePage -- SearchController: contains_controller
    ResultPage -- ResultController: contains_controller
    RouteCreationPage -- RouteCreationController : contains_controller
    LoginPage -- LoginController : contains login controller
    SignupPage -- SignupController : contains signup controller
    LoginController -- AuthenticationController : authenticates
    SignupController -- AuthenticationController : authenticates
    LoginController -- GmailAuthenticationController : authenticates Gmail
    SignupController -- GmailAuthenticationController : authenticates Gmail
    RouteDetailsPage -- RouteDetailsController : contains route controller

    
    UserPage --> UserFollows : manages_follows
    FeedController --> PrivateDatabase : queries
    FeedController --> UserFollows : checks_following
    SearchController --> WikidataAPI : provides_query_to
    ResultController --> WikidataAPI : fetch_results
    SearchController --> PrivateDatabase : searches_for_related_routes
    ResultController --> PrivateDatabase : retrieves_related_routes
    RouteCreationController --> WikidataAPI : provides_query_to
    RouteCreationController --> PrivateDatabase : saves_into
    RouteDetailsController --> WikidataAPI : provides_query_to
    RouteDetailsController --> PrivateDatabase : read_write_data
    UserFollows -->PrivateDatabase : takes_data
    
    PrivateDatabase --> UserData : contains_details
    
    ProfileController --> PrivateDatabase: read_write_data
    
    AuthenticationController --> PrivateDatabase: get_data
    GmailAuthenticationController --> PrivateDatabase: get_data
    
    

    WikidataAPI --> WikiResult : contains details
    PrivateDatabase --> Route : contains details
    
    Route --> Node : includes
```
# 2. Use Case Diagrams

## 2.1 Search Result and Feed Diagrams
_by Kristina, Mutti_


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
    
    User --> ViewFeed
    ViewFeed -. "include" .-> DisplayFeedResults
    
    DisplayFeedResults -. "extend" .-> Like
    DisplayFeedResults -. "extend" .-> Comment
    DisplayFeedResults -. "extend" .-> Save
    DisplayFeedResults -. "extend" .-> Reroute

```


## 2.2 Profile Diagrams

_by Yigit Kaan, Ozgur_

### 2.2.1 Home User Profile

```mermaid
    flowchart
    User --> DeleteAccount;
    User --> EditProfileInfo;
    User --> SeeFollowers;
    User --> SeeFollowing;
    User --> SeeProfilePic;
    
    ChangePassword -."extend".-> EditProfileInfo;
    ChangeUsername -."extend".-> EditProfileInfo;
    ChangeName -."extend".-> EditProfileInfo;
    ChangeProfilePic -."extend".-> EditProfileInfo;
    ChangeVisibility -."extend".-> EditProfileInfo;
    
    RemovePic -."extend".-> ChangeProfilePic;
```

### 2.2.1 Other Users' Profile
```mermaid 
    flowchart
    User --> Follow;
    User --> Unfollow;
    User --> RemoveFollower;
    User --> DisplayProfilePic;
    User --> DisplayFollowers;
    User --> DisplayFollowing;
```
## 2.3 Route Creation
 _by Burak_
```mermaid
  flowchart 
  User --> CreateRoute;
    CreateRoute --> InitiateSearch;
    InitiateSearch--> RetrieveSearchResults;
    RetrieveSearchResults -. "include" .-> DisplaySearchResults;
    DisplaySearchResults-. "extend" .->  ViewDetails;
    DisplaySearchResults-. "extend" .->  AddToRoute;
    

    CreateRoute-. "extend" .->  SaveAsDraft;
    CreateRoute-. "extend" .->  Save;
   
```

## 2.4 Signup and Login
```mermaid
    flowchart
    User --> SignUp;
    User --> Login;
    SignUp-. "extend" .-> signUpWithGoogle;
    Login --> EnterLoginCredentials;
    SignUp --> EnterSignUpCredentials;
    EnterSignUpCredentials --> SignUpValidate;
    SignUpValidate --> EditProfileInfo;
    EnterLoginCredentials --> LoginValidate;
    LoginValidate --> Feed;
    
```

## 2.5 Route Details
 _by Emin_
```mermaid
  flowchart 
    User -. "includes" .-> DisplayWikiData
    User -. "includes" .-> DisplayComments
    User -. "includes" .-> DisplayLikes
    User -. "includes" .-> DisplayRoute
    User -. "extends" .-> ViewProfilePage
    
    DisplayRoute -. "extends" .-> Reroute
    DisplayRoute -. "extends" .-> OpenMaps
    DisplayRoute -. "extends" .-> Like
    DisplayRoute -. "extends" .-> Comment
    DisplayRoute -. "extends" .-> Save
    DisplayRoute -. "extends" .-> Share

```

# 3. Sequence Diagrams
## 3.1 Search Result Diagram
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

## 3.2 Feed Diagram
_by Mutti_

```mermaid
    sequenceDiagram
        participant User
        participant FeedController
        participant Database
        participant FeedPage

        User->>FeedController: viewFeed()
        FeedController->>Database: getFollowing(User)
        Database-->>FeedController: FollowingUsers
        FeedController->>Database: fetchFeed(FollowingUsers)
        Database-->>FeedController: FeedRoutes
        FeedController->>FeedPage: displayFeed(FeedRoutes)
        FeedPage-->>User: displayFeedResults


```

## 3.3 ^Follow(er|ing) Display Diagram
_by Ozgur, Yigit Kagan_

```mermaid
    sequenceDiagram
        participant User
        participant UserPage
        participant UserFollows
        participant PrivateDatabase
        participant UserData
        
        User ->> UserPage: viewProfile(User)
        
        
        alt
        UserPage ->> UserFollows: displayFollowers(User)
        UserFollows ->> PrivateDatabase: getFollowers(User)
        PrivateDatabase ->> UserData: fetchFollowers(User)
        UserData-->> UserPage:Followers
        end
        
        alt
        UserPage ->> UserFollows: displayFollowing(User)
        UserFollows ->> PrivateDatabase: getFollowing(User)
        PrivateDatabase ->> UserData: fetchFollowing(User)
        UserData-->> UserPage:Following
        
        end
        UserPage-->> User: status
        
   
        

        
       
```

Following Display Diagram is quite similar.


## 3.3.1 Display Profile
_by Ozgur, Yigit Kagan_


```mermaid 
    sequenceDiagram
        participant User
        participant UserPage
        participant ProfileController
        participant PrivateDatabase
        
        User ->> UserPage: viewProfile()
        alt DisplayProfile
                UserPage ->> UserPage : displayProfile()
        UserPage ->> PrivateDatabase: fetchProfileData(User)
        PrivateDatabase -->> UserPage: ProfileData
        UserPage -->> User: status
        end
        
        alt EditProfile
        UserPage ->> PrivateDatabase: updateTable(Table, Value) 
        PrivateDatabase -->> UserPage: status
        end
        
        alt EditPfp
        UserPage ->> ProfileController: updateProfilePicture()
        ProfileController ->> PrivateDatabase: updateTable(ProfilePicture, image)
        PrivateDatabase -->> ProfileController: status
        ProfileController -->> UserPage: status
        end
 
    
```

## 3.3.2 Follow/Unfollow
_by Ozgur, Yigit Kagan_


```mermaid 
    sequenceDiagram
    participant User
    participant UserPage
    participant ProfileController
    participant PrivateDatabase
    
    User ->> UserPage: viewProfile()
    UserPage ->> ProfileController: take_action(User)
    alt Follow
        
        ProfileController->>PrivateDatabase: follow(User)
    end
    alt Unfollow
    
    ProfileController->>PrivateDatabase: unfollow(User)
    end
    PrivateDatabase-->>ProfileController: status
    ProfileController-->>UserPage: status
```

## 3.4 Route Creation Diagram
_by Burak_
```mermaid
sequenceDiagram
    participant User
    participant RouteCreationPage
    participant SearchController
    participant Database 
    participant SearchResults


    User->>RouteCreationPage: CreateRoute()
    RouteCreationPage->>SearchController: search(query)
    SearchController->>Database:FetchDestination(query)
    SearchResults->>User:ViewResults
    Database->>Database:search(query)
    Database->>SearchController:Destinations
    SearchController->>SearchResults:Destinations
    SearchResults-->>User:DisplayResults
    User-->>RouteCreationPage:Save(query)
    RouteCreationPage-->>Database:Insert(query)

```

## 3.5 SignUp and Login
_by Taha & Ceylin_
```mermaid
sequenceDiagram
    participant User
    participant UserInterface
    participant Database
    
    alt SignUp
        User-->UserInterface:EnterSignUpCredentials()
        UserInterface-->Database:SignUpValidate()
    end
    
    alt Login
        User-->UserInterface:EnterLoginCredentials()
        UserInterface-->Database:LoginValidate()
    end

```

## 3.6 Route Details
_by Emin_
```mermaid 
    sequenceDiagram
    participant User
    participant RoutePage
    participant RouteController
    participant PrivateDatabase
    
    User ->> RoutePage: viewRoute(RouteId)  
    RoutePage ->> RouteController: take_action(RouteId)

    alt Comment
    RouteController->>PrivateDatabase: comment(RouteId)
    end
    alt Like
    RouteController->>PrivateDatabase: like(RouteId)
    end
    alt Save
    RouteController->>PrivateDatabase: save(RouteId)
    end
    alt Share
    RouteController->>PrivateDatabase: share(RouteId)
    PrivateDatabase-->>RouteController: shareLink
    end
    PrivateDatabase-->>RouteController: status
    RouteController-->>RoutePage: status

    RoutePage ->> RouteController: take_action(RouteId, object)
    alt Reroute
    RouteController->>PrivateDatabase: update(RouteId, object)
    end  
    PrivateDatabase-->>RouteController: status
    RouteController-->>RoutePage: status
```
------------------------------------------
