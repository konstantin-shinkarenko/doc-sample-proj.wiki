Metadata is a very powerful way to enrich your analytics. It's applicable for either video or ad analytics.
Provide metadata to analyse your data under different dimensions, e.g content, audience, device, workflow, player, versioning and so on. 

Conviva categorizes metadata tags into three buckets:
* **Pre-defined**: common, Conviva-defined tags that describe video and ad content, versioning, workflows, etc. The full list of pre-defined tags is further down that page. 
* **Device metadata**. May or may not be auto-detected by Conviva. For Android, Conviva auto-detects device metadata.  
* **Custom Tags**: tags that allows to extend metadata by your specific tags for either video or ad content, per business requirement. 

## Pre-defined and Custom metadata API syntax 
To set pre-defined or custom tags for video content, use the method: 
```
Map<String,Object> contentInfo = new HashMap< >();
contentInfo.put("tag_key", "value");
ConvivaVideoAnalytics.setContentInfo (Map<String, Object> contentInfo);
```

To set pre-defined or custom tags for ad content, use the method:
```
Map<String,Object> adInfo = new HashMap< >();
adInfo.put("tag_key", "value");
ConvivaAdAnalytics.setAdInfo (Map<String, Object> contentInfo);`
```
	
### Pre-Defined Tags

All the mandatory tags are defined below along with their explanations. A code sample is shown after the table.

|Key|Type|Required|Description|
|-----------|---|----|--------|-----|
|**STREAM_URL**
<br>
_**required**_|string|Y|The URL from which the video is initially loaded.|
|**ASSET_NAME**|string|Y|Unique name for each stream/video asset. Values are your choice, but a human-readable text prefixed with the unique video ID works best in most Conviva SDK's.<br/>This provides for clarity in reports and makes most popular content easily identifiable.Pattern: [videoID] Video Title<br/>The following are typical patterns for VOD (movies and episodic content) and Live streams:<br/>```Movie Pattern: [{contentId}] {Movie Title}```<br/>```Sample Value: [12345] The ABC Movie```<br/>```Episode Pattern: [{contentId}] {Show Title} - S:{Season Number}:E{Episode Number} - {Episode Title}```<br/>```Sample Value: [67890] The XYZ Show - S3:E1 - The Pilot Episode```<br/>```Live Stream Pattern: [{channelNumber}] {Chanel Name}```<br/>```Sample Value: [10] PQRS Bay Area```|
|**IS_LIVE**|string|Y|Denotes whether the content is video on-demand or a live stream. Affects the computation and availability of the Conviva metrics.<br/><br/>```{Enum – ConvivaSdkConstants.StreamType.UNKNOWN/LIVE/VOD}```|
|PLAYER_NAME|string|Y|A string value used to distinguish individual apps, players, locations, platforms, and/or deployments. Simple values that are unique across all of your integrated platforms work best here. Do not include the build or version number in this property. The intention is to have a higher-level value to easily configure a filter to isolate the metrics of this Player|
|VIEWER_ID|string|Y for Viewers Module.|A unique identifier to distinguish individual viewers or devices through Conviva's Viewers Module (purchase required). The identifier may be a user's unique username, an email address, a unique device identifier, or a generated GUID.|
|DEFAULT_RESOURCE|string|N|Default video server resource to report for the content. Use when the video server resource cannot be directly inferred from streamUrl.<br/>Examples: EDGECONVIVA SDKT-1, AKAMAI-FREE, LEVEL3-PREMIUM...|
|DURATION|integer|N|Duration of the video content, in seconds.|
|ENCODED_FRAMERATE|integer|N|Encoded frame rate of the video in frames per second.|

Conviva defines few recommended metadata, refer to the ConvivaSdkConstants class for more content metadata parameters.

### Custom Tags

☞ HIGHLY RECOMMENDED: A dictionary defining custom string key/value pairs. You can filter and categorize metrics in Experience Insights (Pulse) based on your specific metadata use-case.


See Integrate: Tags for further details. To add custom tags, add key value pair of String and any Object to the Map.

	// Sample code snippet
	// Dictionary for Content Metadata
	Map<String, Object> contentInfo = new HashMap<String, Object>();
	contentInfo.put("key", "value");

	videoAnalytics.setContentInfo(contentInfo);
	
The following is a code example that creates a Dictionary Map for ContentMetadata along with custom tags:

	// Sample code snippet
	// Dictionary for Content Metadata
	Map<String, Object> contentInfo = new HashMap<String, Object>();
	contentInfo.put(ConvivaSdkConstants.ASSET_NAME, "ASSET_NAME");
	contentInfo.put(ConvivaSdkConstants.PLAYER_NAME, "PLAYER_NAME");
	contentInfo.put(ConvivaSdkConstants.ENCODED_FRAMERATE, 20);
	contentInfo.put(ConvivaSdkConstants.DURATION, 30);
	contentInfo.put(ConvivaSdkConstants.DEFAULT_RESOURCE, "DEFAULT_RESOURCE");
	contentInfo.put(ConvivaSdkConstants.STREAM_URL, "STREAM_URL");
	contentInfo.put(ConvivaSdkConstants.IS_LIVE, false);
	contentInfo.put(ConvivaSdkConstants.VIEWER_ID, "VIEWER_ID");
	contentInfo.put("key", "value");

	videoAnalytics.setContentInfo(contentInfo);
	