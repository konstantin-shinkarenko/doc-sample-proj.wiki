Here's the list of ad events to be reported from your application to Conviva: 
* adAnalytics.reportAdLoaded(Map<String,Object> adInfo);
* adAnalytics.reportAdStarted(Map<String,Object> adInfo);
* adAnalytics.reportAdFailed(Map<String,Object> adInfo, String errorMessage);
* adAnalytics.reportAdSkipped();
* adAnalytics.reportAdEnded();
* adAnalytics.reportAdMetric(ConvivaSdkConstants.PLAYBACK.<KEY_NAME> key, int | long | String | enum value);

TBD: specification for each method