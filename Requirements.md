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
