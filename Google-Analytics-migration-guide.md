This guide provide useful information for developers looking at migrating their iOS apps from Google Analytics (GA) to Piwik. 

The Piwik and GA SDK support the same features and use the same terminology in many areas, but there are also some unique differences. The sections below will show you how to match each GA feature to the appropriate Piwik feature and method call.

### Tracker configuration

Google Analytics

```objective-c
// Configuration options
[GAI sharedInstance].dispatchInterval = 20;

// Initialize tracker
id<GAITracker> tracker = [[GAI sharedInstance] trackerWithTrackingId:@"UA-XXXX-Y"];
```

Piwik

```objective-x

```

### Sending events

*TBD*
