# Prerequisits
Conviva JavaScript SDK can be used for any app written in JS. 

### Initialization
Init the SDK by calling the following API: 
`convivaAnalytics.init(CUSTOMER_KEY, settings, null);`

### Set Device Metadata
`convivaAnalytics.setDeviceMetadata(DEVICE_CATEGORY, "WEB");`

### Init videoAnalytics
`videoAnalytics = convivaAnalytics.buildVideoAnalytics();`

### Report playback request
`videoAnalytics.reportPlaybackRequested()`

