User Dialogues such as:
* pin popup
* accepting strong language / violence
* confirming age
* startover / resume dialogue

Shall be handled using the following API:
On dialogue shown: 

`videoAnalytics.reportPlaybackEvent(ConvivaSdkConstants.USER_WAIT_STARTED);`
 
On dialogue dismiss: 
`videoAnalytics.reportPlaybackEvent(ConvivaSdkConstants.USER_WAIT_ENDED);`