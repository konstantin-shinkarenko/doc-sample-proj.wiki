To handle ads, inform videoAnalytics object that ad block is started: 

`reportAdBreakStarted(/* ConvivaSdkConstants.AdType */ adType, /* ConvivaSdkConstants.AdPlayer */ adPlayer);`

The ideal event for invoking this method is on main video pause, to clear stage for Ad playback.

On ad block ended: 

`videoAnalytics.reportAdBreakEnded()`
