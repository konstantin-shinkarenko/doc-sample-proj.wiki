In case of Conviva Ad module used to integrate against your Ad SDK, there's no need to use the below events.
Conviva captures them automatically. 
If no module available, refer to the below documentation: 

Here's the list of ad events to be reported from your application to Conviva: 
* `adAnalytics.reportAdLoaded(Map<String,Object> adInfo);`
* `adAnalytics.reportAdStarted(Map<String,Object> adInfo);`
* `adAnalytics.reportAdFailed(Map<String,Object> adInfo, String errorMessage);`
* `adAnalytics.reportAdSkipped();`
* `adAnalytics.reportAdEnded();`
* `adAnalytics.reportAdMetric(ConvivaSdkConstants.PLAYBACK.<KEY_NAME> key, int | long | String | enum value);`
Refer to the available list of pre-defined metric keys in the table below. 

TBD: specification for each method


|Key|Description|
|--------------------|-----------|
|PLAYER_STATE|_Requires: enum ConvivaSdkConstants.PlayerState._ All player state changes such as Playing, Buffering etc. should be reported to CONVIVA SDK.|
|BITRATE|_Requires: int (kbps)._ Report new bitrate value on change event (video + audio, or video only if audio isn't available)|
|SEEK_START|_Optional: int (units - ??)_ . Start of seeking or scrubbing by user. If seek position is known, report as the method argument.|
|SEEK_END|_Requires: none_. End of seeking or scrubbing by user|
|PLAY_HEAD_TIME|_Requires: long (seconds or ms - ??)._ Current playback position.|
|BUFFER_LENGTH|_Requires: long (seconds or ms - ??)._ Report current Buffer length of the player.|
|RENDERED_FRAMERATE|Rendered framerate in fps.|
|CDN IP|_Requires: string._ CDN IP address in string format.<br/>☞ NOTE: The Conviva ExoPlayer module can also auto collect the CDN IP. Please contact Conviva Support to enable auto collection.|
