The following includes the architecture recovered from the Wikipedia android application. Upon analysis of the code, the team decided that the app/src/main/org/wikipedia subdirectory was critical, would be the basis for architecture recovery, and will be the source for changes made throughout the project.
   
**[Class Diagrams](#class-diagrams)**
* [main](#main) 
* [baseactivity](#baseactivity) 
* [onthisday](#onthisday) 
* [settingspreferenceloader](#settingspreferenceloader) 
* [notifications](#notifications) 

**[Component Diagrams](#component-diagrams)**
* [Overall View of Main Components](#overall-view-of-main-components) 
* [notifications Component](#notifications-component) 
* [onthisday Component](#onthisday-component)   
* [settings Component](#settings-component) 
* [bridge and concurrency Components](#bridge-and-concurrency-components)
* [media Component](#media-component) 
* [util Component](#util-component)

## Class Diagrams

Only the class diagrams for the wikipedia/main, wikipedia/activity/baseactivity, wikipedia/feed/onthisday, wikipedia/settings/settingspreferenceloader (as well as the basepreferenceloader) and wikipedia/notifications subdirectories were constructed as the classes therein will be altered for downstream feature implementations.

### main 
![mainClassDiagram](https://imgur.com/GJwVYt0.png)

### baseactivity
![baseActivityDiagram](https://imgur.com/Zh1sZnT.png) 

### onthisday 
![OnThisDayClassDiagram](https://imgur.com/Ma2i0lq.png)

### settingspreferenceloader 
![SettingsPreferenceLoader](https://imgur.com/E6RBFCz.png)

### notifications 
![notificationsClassDiagram](https://imgur.com/ndSlVAd.png)

## Component Diagrams

The diagram below depicts a holistic view of the main components within the aforementioned wikipedia subdirectory deemed important to illustrate and are likely to be modified in the upcoming sprints.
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