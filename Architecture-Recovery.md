The following includes the architecture recovered from the Wikipedia android application. Upon analysis of the code, the team decided that the app/src/main/org/wikipedia subdirectory was critical, would be the basis for architecture recovery, and will be the source for changes made throughout the project.
   
**[Class Diagrams](#class-diagrams)**
* [main](#main) 
* [baseactivity](#baseactivity)  
 
#### Release 1
* [onthisday](#onthisday) 
* [settingspreferenceloader](#settingspreferenceloader) 
* [notifications](#notifications)   

#### Release 2
##### Share Reading List
* [Reading list database classes relevant to sharing implementation](#reading-list-database-classes-relevant-to-sharing-implementation)
* [Single reading list changes](#single-reading-list-changes)
* [Reading lists and reading list item view alterations](#reading-lists-and-reading-list-item-view-alterations)

##### Set Up and Enhancement of Trip Planner 
* [Trip database](#trip-database)
* [Trip class/fragment](#trip-class-and-fragment)
* [Date, destination and landmark picker implementations](#date-destination-and-landmark-picker-implementations)
* [Trip integration controller and its associations with trip](#trip-integration-controller-and-its-associations-with-trip)

#### Release 3
##### Article Translator
[Translation of Articles Architecture](#translation-of-articles-architecture)

##### Article Note Taker and Tracker
[Tracking and Note Taking of Articles Architecture](#tracking-and-note-taking-of-articles-architecture)

##### Private Browsing
[Incognito Mode Architecture](#incognito-mode-architecture)

##### Article Image Search
[Search for an Article by Image Architecture](#search-for-an-article-by-image-architecture)

##### Finalization of Trip Planner
* [Landmark Improvements Architecture](#landmark-improvements-architecture)
* [Destination Search History Architecture](#destination-search-history-architecture)

**[Component Diagrams of Existing Components Recovered for Initial Architecture Comprehension](#component-diagrams)**
* [Overall View of Main Components](#overall-view-of-main-components) 
* [notifications Component](#notifications-component) 
* [onthisday Component](#onthisday-component)   
* [settings Component](#settings-component) 
* [bridge and concurrency Components](#bridge-and-concurrency-components)
* [media Component](#media-component) 
* [util Component](#util-component)

# Class Diagrams

The class diagrams for the wikipedia/main, wikipedia/activity/baseactivity, wikipedia/feed/onthisday, wikipedia/settings/settingspreferenceloader (as well as the basepreferenceloader), wikipedia/notifications, wikipedia/travel (specifically, subdirectories contained within will be depicted below) and wikipedia/readinglist (particular subdirectories within were modified) subdirectories were constructed as the classes therein have been altered for feature implementations.  

### main 
![mainClassDiagram](https://imgur.com/GJwVYt0.png)

### baseactivity
![baseActivityDiagram](https://imgur.com/Zh1sZnT.png) 

## Release 1 Features Main Architecture Additions 

Changes were also made to the main and activity (namely the baseactivity.class java) packages shown above.

### onthisday 
![OnThisDayClassDiagram](https://imgur.com/Ma2i0lq.png)

### settingspreferenceloader 
![SettingsPreferenceLoader](https://imgur.com/E6RBFCz.png)

### notifications 
![notificationsClassDiagram](https://imgur.com/ndSlVAd.png)

## Release 2 Features Main Architecture Additions 

### SHARE READING LIST FEATURE

### Reading list database classes relevant to sharing implementation
![Reading list database classes relevant to sharing implementation](https://imgur.com/qrDVmAJ.png)

### Single reading list changes
![Single reading list changes](https://imgur.com/LvV2unG.png)

### Reading lists and reading list item view alterations
![Reading lists and reading list item view alterations](https://imgur.com/1AS7Yx5.png)

### SET UP AND ENHANCEMENT OF THE TRIP PLANNER FEATURE

### Trip database 
![Trip database](https://imgur.com/6ZSufnP.png)

### Trip class and fragment 
![Trip class and fragment](https://imgur.com/hT7XkI2.png)

### Date, destination and landmark picker implementations
![Date, destination and landmark picker implementations](https://imgur.com/sTjiGgO.png)

### Trip integration controller and its associations with trip
![Trip integration controller and its associations with trip](https://imgur.com/7kFhBru.png)

## Release 3 Features Main Architecture Additions 

### TRANSLATION OF ARTICLES ARCHITECTURE
![Class diagram involving main classes Translator, TranslatorDialog, and ShareHandler](https://imgur.com/EvC6pe5.png)

### TRACKING AND NOTE TAKING OF ARTICLES ARCHITECTURE
![Depiction of the main classes involved with this feature and their interactions](https://imgur.com/uP5qWu2.png)

### INCOGNITO MODE ARCHITECTURE
![Illustration of classes altered (no new core classes were introduced) to enable this feature's functionality](https://imgur.com/EIRRv1U.png)

### SEARCH FOR AN ARTICLE BY IMAGE ARCHITECTURE
![Portrayal of core classes that enable article image search](https://imgur.com/5lJVCRd.png)

## FINALIZATION OF TRIP PLANNER FEATURE

### LANDMARK IMPROVEMENTS ARCHITECTURE
![Alterations made to trip planner code to allow storage/retrieval and proper display of landmarks](https://imgur.com/CFrkGf2.png)

### DESTINATION SEARCH HISTORY ARCHITECTURE
![Modifications made to trip planner allow for implementation of destination search history](https://imgur.com/nliPhbb.png)
# Component Diagrams

The diagram below depicts a holistic view of the main components within the aforementioned wikipedia subdirectory deemed important to illustrate. As this is an overview, the changes made for feature implementations will mainly be depicted in the class diagrams above. 

### Overall View of Main Components
![OverallComponentDiagram](https://imgur.com/5S5hhpP.png)

Of said main components, the individual component diagrams for the notifications, feed/onthisday, settings, bridge, concurrency, media, and util components were drawn and displayed below 

### notifications Component  
![NotificationsComponentDiagram](https://imgur.com/U47Bk4o.png)

### onthisday Component
![ComponentDiagram](https://imgur.com/7Dk5ihM.png)

### settings Component
![SettingsComponentDiagram](https://imgur.com/ki5TDuV.png)

### bridge and concurrency Components 
![BridgeAndConcurrencyComponentDiagram](https://imgur.com/n4YbZP9.png)

### media Component
![MediaComponentDiagram](https://imgur.com/b4MTeZs.png)

### util Component
![UtilComponentDiagram](https://imgur.com/Tvv5agj.png)