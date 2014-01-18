[Tracker initialisation](#tracker-initialisation) | [Screen views](#screen-views) | [Custom events](#custom-events) | [Exceptions](#exceptions-and-errors) | [Social integration](#social-integration) | XXX

This guide provide useful information for developers looking at migrating their iOS apps from Google Analytics (GA) to Piwik. 

The Piwik and GA SDK support the same features and use the same terminology in many areas, but there are also some unique differences. The sections below will show you how to match each GA feature to the appropriate Piwik feature and method call.

### Tracker initialisation

Locate the place where the tracker is initialised, most probably in the `AppDelegate` of your app.

**Google Analytics**

```objective-c
// Optional common configuration options
[GAI sharedInstance].dispatchInterval = 20;
[GAI sharedInstance].optOut = YES;
[GAI sharedInstance].dryRun = YES;

// Initialise GA tracker
id<GAITracker> tracker = [[GAI sharedInstance] trackerWithTrackingId:@"UA-XXXX-Y"];

// Tracker specific configuration options
[tracker set:kGAISampleRate value:@"80.0"];
```

**Piwik**

```objective-c
// Initialise Piwik tracker
// The Piwik SDK will need to Piwik server URL to understand where to send analytics data
[PiwikTracker sharedInstanceWithBaseURL:[NSURL URLWithString:PiwikServerURL] siteID:PiwikSiteID authenticationToken:PiwikAuthenticationToken];

// Optional configuration options
[PiwikTracker sharedInstance].dispatchInterval = 20;
[PiwikTracker sharedInstance].optOut = YES;
[PiwikTracker sharedInstance].debug = YES;
[PiwikTracker sharedInstance].sampleRate = 80.0;
```

The main difference is that GA support multiple trackers within the same app while the Piwik SDK support a singleton tracker for all events. Another difference is that GA apply some configuration options on the common GA instance while others on an individual tracker.

Most developers would use only one tracker per app making these differences easy to mitigate.

### Screen views

Track screen views when the user view new content or screens in the app.

**Google Analytics**

```objective-c
// This screen name value will remain set on the tracker and sent with hits until it is set to a new value or to nil.
[tracker set:kGAIScreenName value:@"About"];
// Send the screen view
[tracker send:[[GAIDictionaryBuilder createAppView] build]];
```

**Piwik**

```objective-c
[[PiwikTracker sharedInstance] sendViews:@"Home screen", @"About", self.title];
```

### Custom events

**Google Analytics**

**Piwik**

### Exceptions and errors

**Google Analytics**

**Piwik**

### Social interaction

**Google Analytics**

**Piwik**