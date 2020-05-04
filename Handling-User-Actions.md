Handle specific user actions such as:
* app backgrounding / foregrounding,
* dialogues, 
* pin popups, 
* startover dialogues, 
* video slates, 
* etc

by using the corresponding API as prescribed on the corresponding pages. 

The general syntax of the API is:

`videoAnalytics.reportPlaybackEvent(event_type);`

where 'event_type' is Conviva-defined constant (ConvivaSDKConstants). 