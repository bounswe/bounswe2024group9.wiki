# Class Diagram
### 1.1
```mermaid
classDiagram
    class User {
        -user_id: int
        -username: string
        -password: string
        -Posts: Post[]

        +view_post_details(int post_id):Post post
        +comment(int post_id):Post post
        +run_snippet(string code): string output
    }
    
    class Post {
        -post_id: int
        -post_details: string
        -post_title: string
        -post_code_snippet: string
        -labels: string[]
        -comments: Comment[]
        + run_snippet(string code): string output
        +add_coment(int comment_id)
        
    }
    
    class CodeExecutionApi {
        +run_snippet(string code):string output
    }
    
    class Comment {
        -comment_id: int
        -post_id: int
        -user_id: int
        -text: string
        -code_snippet: string
    }
    
    class SearchQuery {
        +queryText: string
        +filters: FilterOptions
        +executeSearch(): SearchResult[]
    }

    class FilterOptions {
        +dateRange: DateRange
        +languages: string[]
        +tags: string[]
        +applyFilters()
    }

    class ProgrammingLanguage {
        +FILL HERE: string

    }


    User --> Post : views post/comments
    User --> SearchQuery : initiates
    SearchQuery --> Post : returns
    SearchQuery --> ProgrammingLanguage : returns
    ProgrammingLanguage --> ProgrammingLanguage : related to
    Post --> CodeExecutionApi : runs snippet
    Post --> Comment : contains comment
```

# Use Case Diagrams

### 2.1 Post Details & Code Execution
_by Kristina, Serhan_

```mermaid
  flowchart 
  User --> ViewPost;
  ViewPost-->ExecuteCodeSnippet;
  ViewPost-->Comment;
  ViewPost-->Report
  Comment-. includes .-> AddCommentDescription;
  Comment-. extends .-> AddCodeSnippet;
  ViewPost-->Upvote/Downvote
  
 ```

### 2.2 Post Creation
_by Damla_
 ```mermaid
     flowchart 
  User --> CreatePost;
  CreatePost-. includes .->AddTitle;
  CreatePost-. includes .->AddBody;
  CreatePost-. includes .->SpecifyLanguage;
  CreatePost-->Comment
  AddBody-->AddCodeSnippet
  ```

### 2.3 Browsing Programming Languages
_by Eray_

```mermaid
flowchart

    User --> BrowseLanguages;
    BrowseLanguages -. "include" .-> FilterLanguages;
    BrowseLanguages -. "include" .-> SearchLanguages;
    BrowseLanguages -. "include" .-> ViewRelatedLanguages;
    BrowseLanguages --> viewPost;
    
```

 # Sequence Diagrams
 
 ### 3.1 Code Execution 
 _by Kristina_
 
 ```mermaid
sequenceDiagram
    participant User
    participant PostDetailsPage
    participant CodeExecutionApi
    
    User->>PostDetailsPage: run_code_snippet();
    PostDetailsPage->>CodeExecutionApi: run_snippet(string code);
    CodeExecutionApi-->>PostDetailsPage: string code_output;
    PostDetailsPage-->>User:display_output();
```

### 3.2 Commenting
_by Damla, Serhan_

```mermaid
sequenceDiagram
   participant User
   participant PostDetailsPage
   participant CommentDatabase
   
alt Add Comment
    User ->> PostDetailsPage: writeComment()
    PostDetailsPage ->> CommentDatabase: storeComment()
    CommentDatabase -->> PostDetailsPage: commentStored()
    PostDetailsPage -->> User: displayComment()
end

alt Edit Comment
    User ->> PostDetailsPage: editComment()
    PostDetailsPage ->> CommentDatabase: updateCommentInDB()
    CommentDatabase -->> PostDetailsPage: commentUpdated()
    PostDetailsPage -->> User: displayUpdatedComment()
end

alt Delete Comment
    User ->> PostDetailsPage: deleteComment()
    PostDetailsPage ->> CommentDatabase: deleteCommentFromDB()
    CommentDatabase -->> PostDetailsPage: commentDeleted()
    PostDetailsPage -->> User: confirmCommentDeletion()
end
```

#### 3.3 Browsing Programming Languages
_by Mutti_

```mermaid
sequenceDiagram
    participant User
    participant Browser
    participant LanguageController
    participant WikidataAPI

    User->>Browser: Apply Filters/Search
    Browser->>LanguageController: getFilteredLanguages(filters)
    LanguageController->>WikidataAPI: queryLanguages(filters)
    WikidataAPI-->>LanguageController: filteredLanguages
    LanguageController-->>Browser: displayLanguages(filteredLanguages)

    User->>Browser: Select Language for Details
    Browser->>LanguageController: getLanguageDetails(languageId)
    LanguageController->>WikidataAPI: fetchLanguageDetails(languageId)
    WikidataAPI-->>LanguageController: languageDetails
    LanguageController-->>Browser: displayLanguageDetails(languageDetails)
```

#### 3.4 Profile Page
_by Emin_

```mermaid 
    sequenceDiagram
        participant User
        participant UserController
        participant PrivateDatabase
        
        alt DisplayProfile
        User ->> UserController: viewProfile()
        UserController ->> PrivateDatabase: fetchProfileData(User)
        PrivateDatabase -->> UserController: ProfileData
        UserController -->> User: status
        end
        
        alt GetQuestions
        User ->> UserController: viewQuestions()
        UserController ->> PrivateDatabase: getQuestions(User)
        PrivateDatabase -->> UserController: Questions
        UserController -->> User: status
        end
        
        alt GetComments
        User ->> UserController: viewComments()
        UserController ->> PrivateDatabase: getComments(User)
        PrivateDatabase -->> UserController: Comments
        UserController -->> User: status
        end
        
        alt GetBookmarks
        User ->> UserController: viewBookmarks()
        UserController ->> PrivateDatabase: getBookmarks(User)
        PrivateDatabase -->> UserController: Bookmarks
        UserController -->> User: status
        end
        
        alt EditName
        User ->> UserController: updateName(Name)
        UserController ->> PrivateDatabase: updateTable(Table, Name) 
        PrivateDatabase -->> UserController: status
        UserController -->> User: status
        end
        
        alt EditPassword
        User ->> UserController: updatePassword(Password)
        UserController ->> PrivateDatabase: updateTable(Table, Password) 
        PrivateDatabase -->> UserController: status
        UserController -->> User: status
        end
        
        alt EditProfilePicture
        User ->> UserController: updateProfile(Image)
        UserController ->> PrivateDatabase: updateTable(Table, Image)
        PrivateDatabase -->> UserController: status
        UserController -->> User: status
        end
```

#### 3.5 SignUp, Login, Logout
_by Emin_
```mermaid
sequenceDiagram
    participant User
    participant UserController
    participant PrivateDatabase
    
    alt SignUp
        User->>UserController:signUp(Name, Email, Password)
        UserController ->> PrivateDatabase: saveUser(Name, Email, Password)
        PrivateDatabase -->> UserController: status
        UserController -->> User: status
    end
    
    alt Login
        User-->UserController:logIn(Email, Password)
                UserController ->> PrivateDatabase: checkUser(Email, Password)
        PrivateDatabase -->> UserController: status
        UserController -->> User: status
    end
    alt LogOut
        User-->UserController:logOut()
                UserController ->> PrivateDatabase: endSession(User)
        PrivateDatabase -->> UserController: status
        UserController -->> User: status
    end
```