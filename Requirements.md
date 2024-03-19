## 1. Functional Requirements
### 1.1  User Requirements
#### 1.1.1 User Types
##### 1.1.1.1 **Guests**
   - 1.1.1.1.1 Guests should be able to view only a part of the routes shared by others.
   - 1.1.1.1.2 Guests shouldn’t be able to see routes, re-routes, or comments made by other people.
   - 1.1.1.1.3 Guests shall not be able to share their routes.
   - 1.1.1.1.4 Guests should be able to sign up if they want to.
   - 1.1.1.1.5 Guests shall not be able to see all details of a route.

##### 1.1.1.2 **Basic Users**
   - 1.1.1.2.1 Basic users shall be able to perform the same actions as guests.
   - 1.1.1.2.2 Basic users shall be able to share their routes, make comments to the people they are allowed to follow.
   - 1.1.1.2.3 Basic users should be able to get mails about important actions on their accounts and recommended routes.
   - 1.1.1.2.4 Basic users should be able to route, re-route other users’ routes.

##### 1.1.1.3 **Contributors**
   - 1.1.1.3.1 Contributors shall be able to perform the same actions as basic users.
   - 1.1.1.3.2 Contributors should be able to take some privileged actions such as correction on information given in a route.
   - 1.1.1.3.3 Contributors should be able to edit node information.

##### 1.1.1.4. **Admins**
   - 1.1.1.4.1 Admins shall be able to perform the same actions as contributors.
   - 1.1.1.4.2 Admins shall be able to edit, remove, delete, lock routes.
   - 1.1.1.4.3 Admins shall be able to remove re-routes, comments, and users if unusual activity is performed by the user.
   - 1.1.1.4.4 Admins shall be able to choose which users can post.

#### 1.1.2 User Interactions
##### 1.1.2.1 **With Other Users**
  - 1.1.2.1.1 All users shall be able to block a specific user they wanted.
  - 1.1.2.1.2 All users except guests shall be able to report abusing actions of other users.
  - 1.1.2.1.3 All users should be able to set who can visit their pages.
- 1.1.2.1.4  All users except guests can like and comment on trips of the users they follow.
- 1.1.2.1.5 Users shall be able to reroute the trips of other users.
- 1.1.2.1.6 Users shall be able to turn off comments during post creation.Original poster shall be able to delete any comment under his/her post.

##### 1.1.2.2 **With the App**
  - 1.1.2.2.1 All users shall be able to search routes that include a specific node.
  - 1.1.2.2.2 All routes should be sorted with respect to several different criteria such as most routed, most rerouted, longest route, etc.
- 1.1.2.2.3 App shall provide users a feed mechanism in which they can see routes shared by the people they follow.
- 1.1.2.2.4 Users shall be able to customize their profiles with photos and other relevant information. This page will also contain the number of followed users and followers.
- 1.1.2.2.5 A new registered user should be able to see hot routes that are publicly shared by other users.

#### 1.1.3 **Sign Up & Login**
- 1.1.3.1 Users should provide an appropriate and unique username along with a valid e-mail address, and passwords to sign up.
- 1.1.3.2 Users should also be able to use their mobile number.
- 1.1.3.3 Given e-mail address shall be confirmed.
- 1.1.3.4 User password should be strong, meeting specific criteria.
- 1.1.3.5 Users can login by inputting their e-mail or phone number with their password, or a direct link to their mail addresses.
- 1.1.3.6 Users should be able to sign up to the system with their existing other accounts such as Instagram, Meta, or X.

#### 1.1.4 Profile Preferences
- 1.1.4.1 All users shall be able to update their passwords with a confirmation link to their mail addresses sent.
- 1.1.4.2 Basic users, admins, and contributors should be able to control who can view their pages.
- 1.1.4.3 Guests should be able to see unrestricted accounts’ posts.
- 1.1.4.4 All users except guests shall have their profile pages.
- 1.1.4.5 All users except guests shall be able to edit their profile information.
- 1.1.4.6 All users except guests shall be able to edit their profile information such as profile photo, hiding their followers & followings.
- 1.1.4.7 Users should be able to delete their accounts.
- 1.1.4.8 Users shall be able to report other users' posts.

#### 1.1.5 Social Interaction
##### 1.1.5.1 **Interaction with other users**
- 1.1.5.1.1 Users can follow each other and can see the favourite trips and recommendations of the users they follow.
- 1.1.5.1.2 Users can like and comment on trips of the users they follow.
- 1.1.5.1.3 There shall be a blocking mechanism.If a user blocks someone,the blocked user will be able to see the profile of the user who blocked him/her.
- 1.1.5.1.4 Users shall be able to re-share the trips of other users. 
- 1.1.5.1.5 There shall be a private messaging system.Each user shall be able to decide who can send private messages to him/her.
- 1.1.5.1.6 Users shall be able to turn off comments during post creation.Original poster shall be able to delete any comment under his/her post.
- 1.1.5.1.7 Users shall be able to make his/her profile private and only his/her followers can view the profile

##### 1.1.5.2 **Interaction with the app**
- 1.1.5.2.1 There shall be a filtering system which uses several criteria like location,type of activity and user ratings.
- 1.1.5.2.2 There shall be a ranking system to recognize the top contributors who consistently share high-quality trips and give useful recommendations.
- 1.1.5.2.3 Users shall be able to customize their profiles with photos and other relevant information.This profile will also contain the number of followed users and followers.
- 1.1.5.2.4 There shall be a feedback mechanism for users to provide feedback on how to improve the app,report issues and spam accounts.
- 1.1.5.2.5 There shall be a rating system which provides users with opportunity to rate the trips of other users.During the post creation,the original poster shall be able to decide who shall be able to rate his/her trips.

##### 1.1.5.3 **Interaction with other platforms**
- 1.1.5.3.1 Users shall also be able to share their trips on other platforms like Facebook and Instagram.
- 1.1.5.3.2 Users shall be able to connect their accounts to Facebook or Instagram,which will be visible to other users.

#### 1.1.6 Notifications
##### 1.1.6.1 **Account related**
- 1.1.6.1.1 A notification should be sent to the user when the user did not login for a long time.
- 1.1.6.1.2 A welcome notification shall be sent to the user when the user first creates an account.
##### 1.1.6.2 **Social interaction notifications**
- 1.1.6.2.1 A notification shall be made when user y follows user x
- 1.1.6.2.2 A notification shall be made when user y likes the route of user x
##### 1.1.6.3 **Recomendation Notifications**
- 1.1.6.3.1 New Routes should be suggested to users by the system.

### 1.2. System Requirements
### 1.2.1 Feed Mechanism
- 1.2.1.1 All users should see routes shared by the people they follow publicly in their feed excluding the user itself.
- 1.2.1.1 Routes in the feed should include the following information: city, country, username, profile photo of the user, route title, starting and ending of route, number of likes, an optional text message, and no comments.
- 1.2.1.2 If user consumes all the routes shared, then the feed shall be filled with hot routes.
- 1.2.1.3 If a user flags a post as "Not interested", then the route in question should be removed from the page immediately.

### 1.2.2 Routes
#### 1.2.2.1 POI Configuration
* 1.2.2.1.1 Each POI must have its own page; this page includes a general information section about the POI, comments of users about this POI, etc. (tentative)
* 1.2.2.1.2 The POI page shall be able to accommodate text, image and video files.
* 1.2.2.1.3 The user shall be able to create, modify or delete pages for a POI.
* 1.2.2.1.4 In accordance with the above requirement, there should be a user POI and a privileged POI such that the privileged POI page can only be modified by admins. 
* 1.2.2.1.5 POI pages should be able to be linked/grouped together.

#### 1.2.2.2 Route Configuration
* 1.2.2.2.1 The user shall be able to create routes.
* 1.2.2.2.2 The user shall be able to modify routes created by themselves.
    - 1.2.2.2.2.1 The user shall be able to add/remove POI.
    - 1.2.2.2.2.2 The user shall be able to rename the route.
    - 1.2.2.2.2.3 The user shall be able to edit the description of the route.
* 1.2.2.2.3 The user shall be able to delete routes.
* 1.2.2.2.4 The user shall be able to import/export routes.
    - 1.2.2.2.4.1 There should be multiple import/export formats such as links, file formats, etc.
* 1.2.2.2.5 The user should be able to copy routes of other users
* 1.2.2.2.6 The user should have the copy as their own route.
* 1.2.2.2.7 As an extension, the user shall be able to share routes online.
* 1.2.2.2.8 Users should be able to create route lists/collections. These collections should have their own pages and provide information about the set of POI whenever possible. 
* 1.2.2.2.9 User shall be able to see their current route (the route they are on at the moment) or a planned route (a route they intend to take) along with their location (so that the user shall see their location relative to the planned route)

#### 1.2.2.3 Route Options
* 1.2.2.3.1 Each route shall have a name and an optional description.
* 1.2.2.3.2 Users shall be able to add text or image to the description of a route. Users should be able to add video to the description of a route.
* 1.2.2.3.3 A route shall have tags for classification.
* 1.2.2.3.4 Tags should be defined by users; yet, similar tags should be grouped together to provide ease of use.
* 1.2.2.3.5 Routes should have an overview page created by the user. This page should accommodate all features described above in this section.


### 1.2.3 Online Services
#### 1.2.3.1 Map
* 1.2.3.1.1 The user shall see the route on a map.
* 1.2.3.1.2 Users shall see directions to the next POI on a route.
* 1.2.3.1.3 Directions provided to the user shall be flexible; that is, directions to the next POI should be updated in real-time whenever the user strays from the provided path. 
* 1.2.3.1.4 The map shall be provided within the app. Google Maps or OSM APIs may be used. 

### 1.2.4 Offline Services
* 1.2.4.1 The users shall be able to save routes for offline use (exporting?) and view them without any internet connections.
* 1.2.4.2 While saving offline routes, system shall keep track of only POI included within the route rather than an area (as would be on map download).
* 1.2.4.3 Direction service of an offline route need not be flexible. 
* 1.2.4.4 If possible, system should still provide location services while offline.
* 1.2.4.5 The users shall be able to download maps rather than the route while trying to download a route.
* 1.2.4.6 The system shall only allow map downloads along with a route download, as standalone map downloads are already provided by Google Maps or OSM and may create overhead for the system.
* 1.2.4.7 Map downloaded shall mimic Google Maps or OSM downloads with some differences:
    - 1.2.4.7.1 Area shall be large enough to cover the route but not too large. 
    - 1.2.4.7.2 Map should contain all POI in the area and nothing other than the POI in the area (not final).

## 2. Non-Functional Requirements
### 2.1 Security
* 2.1.1  Each user shall be able to decide which data,like email and location, shall be visible to other users.
* 2.1.2 Strong encryption mechanisms shall be implemented to ensure that no third parties shall be able to access any sensitive data.
* 2.1.3 A user-friendly and easy-to-use password recovery mechanism shall be implemented.
* 2.1.4 Some tips shall be provided to users to ensure that they create strong passwords.
* 2.1.5 Strict controls shall be implemented to restrict the access to sensitive data like email and phone numbers.These data shall only be accessed when it is necessary,like password recovery.
* The system should use HTTPS over HTTP protocol to provide more security.
### 2.2 Response
* 2.2.1 A request by the user to the server such as searching a node, or route etc. should be responded less than 2 seconds. 
* 2.2.2 User shouldn’t make more than two requests at a time.
### 2.3 Availability
* 2.3.1 The application shall be available on both a website and a native mobile application on Android platforms.
* 2.3.2 The application should support English and Turkish characters.
### 2.4 Reliability
* 2.4.1 Application should always run on the server always
