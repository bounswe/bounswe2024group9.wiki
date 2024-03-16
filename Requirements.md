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

## 2. System Requirements
### 2.1 Feed Mechanism
- 2.1.1 All users should see routes shared by the people they follow publicly in their feed excluding the user itself.
- 2.1.1 Routes in the feed should include the following information: city, country, username, profile photo of the user, route title, starting and ending of route, number of likes, an optional text message, and no comments.
- 2.1.2 If user consumes all the routes shared, then the feed shall be filled with hot routes.
- 2.1.3 If a user flags a post as "Not interested", then the route in question should be removed from the page immediately.

# Routes
## POI Configuration
* Each POI must have its own page; this page includes a general information section about the POI, comments of users about this POI, etc. (tentative)
* The POI page shall be able to accommodate text, image and video files.
* The user shall be able to create, modify or delete pages for a POI.
* In accordance with the above requirement, there should be a user POI and a privileged POI such that the privileged POI page can only be modified by admins. 
* POI pages should be able to be linked/grouped together.

## Route Configuration
* The user shall be able to create routes.
* The user shall be able to modify routes created by themselves.
    - The user shall be able to add/remove POI.
    - The user shall be able to rename the route.
    - The user shall be able to edit the description of the route.
* The user shall be able to delete routes.
* The user shall be able to import/export routes.
    - There should be multiple import/export formats such as links, file formats, etc.
* The user should be able to copy routes of other users
* The user should have the copy as their own route.
* As an extension, the user shall be able to share routes online.
* Users should be able to create route lists/collections. These collections should have their own pages and provide information about the set of POI whenever possible. 
* User shall be able to see their current route (the route they are on at the moment) or a planned route (a route they intend to take) along with their location (so that the user shall see their location relative to the planned route)
* Routes shall span one or more days.

## Route Options
* Each route shall have a name and an optional description.
* Users shall be able to add text or image to the description of a route. Users should be able to add video to the description of a route.
* A route shall have tags for classification.
* Tags should be defined by users; yet, similar tags should be grouped together to provide ease of use.
* Routes should have an overview page created by the user. This page should accommodate all features described above in this section.


# Online Services
## Map
* The user shall see the route on a map.
* Users shall see directions to the next POI on a route.
* Directions provided to the user shall be flexible; that is, directions to the next POI should be updated in real-time whenever the user strays from the provided path. 
* The map shall be provided within the app. Google Maps or OSM APIs may be used. 

## Offline Services
* The users shall be able to save routes for offline use (exporting?) and view them without any internet connections.
* While saving offline routes, system shall keep track of only POI included within the route rather than an area (as would be on map download).
* Direction service of an offline route need not be flexible. 
* If possible, system should still provide location services while offline.
* The users shall be able to download maps rather than the route while trying to download a route.
* The system shall only allow map downloads along with a route download, as standalone map downloads are already provided by Google Maps or OSM and may create overhead for the system.
* Map downloaded shall mimic Google Maps or OSM downloads with some differences:
    - Area shall be large enough to cover the route but not too large. 
    - Map should contain all POI in the area and nothing other than the POI in the area (not final).
