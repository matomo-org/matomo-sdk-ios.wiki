This guide provide useful information for developers looking at migrating their iOS apps from Google Analytics (GA) to Piwik. 

The Piwik and GA SDK support the same features and use the same terminology in many areas, but there are also some unique differences. The sections below will show you how to match each GA feature to the appropriate Piwik feature and method call.

### Tracker initialisation

Locate the place where the tracker is initialise, more probably in the `AppDelegate` of your app.

**Google Analytics**

```objective-c
// Optional configuration options
[GAI sharedInstance].dispatchInterval = 20;
[GAI sharedInstance].optOut = YES;
[GAI sharedInstance].optOut = dryRun;

// Initialise GA tracker
id<GAITracker> tracker = [[GAI sharedInstance] trackerWithTrackingId:@"UA-XXXX-Y"];
```

**Piwik**

```objective-c
// Initialise Piwik tracker
[PiwikTracker sharedInstanceWithBaseURL:[NSURL URLWithString:PiwikServerURL] siteID:PiwikSiteID authenticationToken:PiwikAuthenticationToken];

// Optional configuration options
[PiwikTracker sharedInstance].dispatchInterval = 20;
[PiwikTracker sharedInstance].optOut = YES;
[PiwikTracker sharedInstance].debug = YES;
[PiwikTracker sharedInstance].sampleRate = 80;
```

### Sending events

*TBD*