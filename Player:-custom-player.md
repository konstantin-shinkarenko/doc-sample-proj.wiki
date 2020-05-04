Conviva SDK can be used to integrate video players using explicit metric reporting using the ConvivaVideoAnalytics class methods.
The major API methods shall be used for this purpose: 
 
To report playback metrics: 
`ConvivaVideoAnalytics.reportPlaybackMetric(String key, Object… val); `
It accepts multiple/zero values for the second argument.
The values of the supported "key" argument are defined as Conviva constants (see the below table). 

To report fatal playback error AND quit the session: 
`ConvivaVideoAnalytics.reportPlaybackFailed(errorMessage, contentInfo);`
This method takes errorMessage string as the first mandatory argument. 
The 2nd argument 'contentInfo' is optional. If not provided, Conviva SDK will use metadata previously reported by setContentInfo() or metadata passed along with reportPlaybackRequested() call. 

|Event|Description|API Usage|
|--------------------|-----------|---------|
|PLAYER_STATE|All player states such as Playing, buffering etc. should be reported to CONVIVA SDK.||
|SEEK_START|Start of seeking or scrubbing by user||
|Play Head Time|Report PlayHead Time.||
|Buffer Length|Report Buffer length of the player.||
|Rendered Framerate|Rendered framerate in fps.|```reportPlaybackMetric(ConvivaSdkConstants.PLAYBACK.RENDERED_FRAMERATE, 100);```|
|CDN IP|CDN IP address in string format.<br/>☞ NOTE: The Conviva ExoPlayer module can also auto collect the CDN IP. Please contact Conviva Support to enable auto collection.|```reportPlaybackMetric (ConvivaSdkConstants.PLAYBACK.CDN_IP, ipaddr);```|
