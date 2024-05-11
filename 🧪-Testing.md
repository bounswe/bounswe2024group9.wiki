# 1. User Tests

## 1.1. Mobile Search
_by Kristina_

The goal of this user test is to check the functionalities of Wiki search on our mobile application.

Prerequisite: Must be logged in (first two steps)

| **Steps** | **Expected Result** | **Actual Result** | **Notes** |
| --------------------------------- | ------------------------------------------- | ---- | -------------------------------- | 
| 1. Open the mobile app from [here](https://github.com/bounswe/bounswe2024group9/blob/main/BuRouteMobile/deploy/app-release.apk) and run it on your android device| You should see a Login page first with username and password fields, a login button, and a login with google button| Pass || 
| 2. Write credentials username: "tester" and password: "Tester123"| You should be redirected to a page with title "Wikidata Search". You should see a text box saying "Search Wikidata". | Pass ||
| 3. Search for "Hagia sophia" (a typical search result with all information available at Wikidata)| You should see different results with a short description including Hagia Sophia | Partial | The results were correct, but there was no description for any of them (not even Hagia Sophia) and there was a line saying "Total Matches" which I believe is unnecessary here, I also noticed there were results missing - only results with sophia show up but htere should be more results containing "hagia" in their name showing up. See screenshot below.|
| 4. Click on "Hagia Sophia" result | You should be redirected to a "Search Result Detail" titled page. It should contain the result's geolocation (latitude, longitude), photograph, description, nearest 5 locations, 5 locations from the same historical period, a link to Wikipedia, and an "add to node" option. | Pass | |
| 5. Click on "Column of Justinian" from the "Historical Periods" section | You should be redirected to a "Search Result Detail" page similar to the one in step 4. but it should contain all of the same result for "Column of Justinian"| Pass ||
| 6. Click on "Haci Besir Aga Fountain" from the "Nearby" section | You should be redirected to a "Search Result Detail" page similar to the one in step 4. but it should contain all of the same result for "Haci Besir Aga Fountain"| Fail | The app crashed with just a white screen showing for me.|


As the test failed I have submitted a bug report in form of an issue [here](https://github.com/bounswe/bounswe2024group9/issues/162). Therefore, this test shall be repeated once the bug is solved. 


