When the video playback ends; we recommend that the application cleans up VideoAnalytics and cleans up SDK while gracefully exiting from the application respectively. You can add cleanup hooks at appropriate places.

Use release(); to reset the VideoAnalytics and SDK.
```
videoAnalytics.release();
adAnalytics.release(); // if initialized
ConvivaAnalytics.release();
```