# Conventions To Follow

## Naming
Follow the convention of prefixing the type, as in `type_foo_bar.xml`. Examples: `fragment_contact_details.xml, view_primary_button.xml, activity_main.xml.`  
Similarly, this convention applies to ids: `feature_button_next`.

## File Structure
Organize files by feature, with subdirectories if applicable.
```
project
│   README.md
│
└───travel
│   │   
│   │
│   └───database
│   |
│   │
│   └───destinationpicker
│       │   file111.txt
│       │   file112.txt
│       │   ...
│   
└───privatebrowsing
    │   file021.txt
    │   file022.txt
```


## Binding
Use ButterKnife to bind XML elements to Java variables.   
```java
@BindView(R.id.id_of_thing)
```
Do not use 
```java
variable.findViewById(R.id.id_of_thing)
```


## strings.xml
Any text that appears in the app should be added as string resources. Naming convention applies.

Bad

```xml
<string name="network_error">Network error</string>
<string name="call_failed">Call failed</string>
<string name="map_failed">Map loading failed</string>  
```
Good

```xml
<string name="error_message_network">Network error</string>
<string name="error_message_call">Call failed</string>
<string name="error_message_map">Map loading failed</string>
```

## Layouts
For UI, avoid nested views: use ConstraintLayout when possible  
Check [this](https://developer.android.com/training/constraint-layout/index.html) out for more information.


Inspired by [this reference](https://github.com/futurice/android-best-practices)  
Coding Style in [Java](https://github.com/twitter/commons/blob/master/src/java/com/twitter/common/styleguide.md)
