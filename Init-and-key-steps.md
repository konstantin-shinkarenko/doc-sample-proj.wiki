### 1. Add Conviva libraries to your project / dependencies configuration
NOTE: Add jcenter() repository in your root file to automatically install Conviva dependencies via Gradle. 

Add core SDK: 
```
implementation 'com.conviva.sdk:conviva--sdk:4.0+'
```

If using ExoPlayer, add ExoPlayer module SDK: 
```
implementation 'com.conviva.sdk:conviva-exoplayer-sdk:4.0+'
```

### 2. Init ConvivaAnalytics
Init the SDK by initialising ConvivaAnalytics object: 
```
init(Context appContext, String customerKey); // Production settings
public static void init(Context appContext, String customerKey, Map<string, object> settings); // use settings for Debug release
```
* appContext: Android application context
* customerKey: String to identify specific customer account. Different keys shall be used for development / debug versus production environment. Find your keys on the [account info](https://pulse.conviva.com/account_info) page in Pulse
* settings: Map of Conviva settings. The allowed settings are:<br/><br/>		

```ConvivaSdkConstants.GATEWAY_URL (Touchstone URL)```<br/>		```ConvivaSdkConstants.LOG_LEVEL. This enables debug logs.```<br/><br/>The 'settings' object shall not be passed / set to null in production.
To enable debug mode, pass the 'settings' object as 3rd argument: 
`public static void init(Context appContext, String customerKey, Map<string, object> settings);`
|Parameter|Description|
|---------|-----------|
|Context |Android application context|
|CustomerKey|String to identify specific customer account. Different keys shall be used for development / debug versus production environment. Find your keys on the [account info](https://pulse.conviva.com/account_info) page in Pulse|
|Settings|Map of Conviva settings. The allowed settings are:<br/><br/>		```ConvivaSdkConstants.GATEWAY_URL (Touchstone URL)```<br/>		```ConvivaSdkConstants.LOG_LEVEL. This enables debug logs.```<br/><br/>The 'settings' object shall not be passed / set to null in production.|

	if(BuildConfig.DEBUG){
	   Map<String, Object&t; settings = new HashMap<String, Object>();
	   String gatewayUrl = "<https://TEST_CUSTOMER_KEY.testonly.conviva.com";
	   settings.put(ConvivaSdkConstants.GATEWAY_URL, gatewayUrl);
	   settings.put(ConvivaSdkConstants.LOG_LEVEL, ConvivaSdkConstants.LogLevel.DEBUG);
	   ConvivaAnalytics.init (getApplicationContext(), TEST_CUSTOMER_KEY, settings);
	}
        else {
	       //production release
   	       ConvivaAnalytics.init (getApplicationContext(), PRODUCTION_CUSTOMER_KEY);
	}

☞ IMPORTANT: Please remove the Touchstone gatewayUrl and LogLevel settings for your production release.
NO need to explicitly set gatewayUrl for production: the Conviva SDK has the right default value. 


### 3. Set Device Metadata
For Android, Conviva detects device metadata automatically. 
However, if you are implementing Conviva on a Set Top Box or other custom Android device, check the aspects of implementation with your Conviva representative, as it may require providing device metadata explicitly. 

### 4. Init videoAnalytics
```
// videoAnalytics would be used throughout the integration.
ConvivaVideoAnalytics videoAnalytics = ConvivaAnalytics.buildVideoAnalytics(getApplicationContext());
```
### 5. Init adAnalytics
Required only if video application supports Ad functionality (either server-side or client-side). 
```
// adAnalytics would be used throughout the integration.
ConvivaAdAnalytics convivaAdAnalytics = ConvivaAnalytics.buildAdAnalytics(getApplicationContext(), videoAnalytics);
```

[NEXT STEP](https://github.com/konstantin-shinkarenko/doc-sample-proj/wiki/Set-Metadata)
