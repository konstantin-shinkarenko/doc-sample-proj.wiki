Conviva Android Sensor integration. 
Prerequisites: 
To start, you need CUSTOMER_KEYs for your account: 
Conviva provides two accounts: one for test, one for production. 
Respectively, you will get two keys: TEST and PROD. 
Obtain your CUSTOMER_KEY here: [Pulse - Account Info](https://pulse.conviva.com/settings/account_summary). 
Ask your Conviva representative for assistance if you have problems logging in.  

The key steps for integration: 
* Install the library
* Init using the CUSTOMER_KEY
* Set Device Metadata (NOTE: check which fields are required for your platform / player, Conviva auto-detects certain value to make it easier);
* Implement reporting: 
* * Report user playback request along with metadata (content, workflow, audience, etc)
* * Report video events OR pass player object reference to Conviva for auto-detection
* * Report ad events (if applicable)
* * Report user actions (backgrounding, user dialogue, etc)
* * Report end of playback
* Once done -  do sanity check using self-validation: [App Manager -> Validate Build](https://apps.conviva.com/verification/setup-environment)
* Submit the app to Conviva for certification and get thumbs up! 
* Go live with your app - swap your TEST CUSTOMER_KEY by the PROD one, and make sure NO gatewayUrl for Touchstone used! 
* Analyse your data in Pulse and improve your viewer experience - let's make video experience better! 
