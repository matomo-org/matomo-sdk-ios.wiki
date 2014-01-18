[Overview](#overview) | [Tracker initialisation](#tracker-initialisation) | [Screen views](#screen-views) | [Custom events](#custom-events) | [Exceptions](#exceptions-and-errors) | [Social integration](#social-integration) | XXX

This guide provide useful information for developers looking at migrating their iOS apps from Google Analytics (GA) to Piwik. 

The Piwik and GA SDK support the same features and use the same terminology in many areas, but there are also some unique differences. The sections below will show you how to match each GA feature to the appropriate Piwik feature and method call.

### Overview

| Feature | Piwik SDK | GA SDK |
| ------- | :---------: | :------: |
| Tracker configuration | X | X |
| Screen views | X | X |
| Custom events | X | X |
| Exceptions and errors | X | X |
| Social interaction | X | X |
| Sessions | X | X |
| Searches | X |   |
| Custom dimensions & metrics | partly | X |
| Ecommerce | partly | X |
| Campaigns | planned  | X |
| User timings | planned | X |
| User timings | planned | X |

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

The main difference is that GA support multiple trackers within the same app while the Piwik SDK support a singleton tracker for all events. Another difference is that GA apply some configuration options on the common GA instance while others are set on an individual tracker.

Most developers would use only one tracker per app making these differences easy to mitigate.

### Screen views

Track screen views when the user view new content or screens in the app.

**Google Analytics**

```objective-c
id<GAITracker> tracker = [[GAI sharedInstance] defaultTracker];
// This screen name value will remain set on the tracker and sent with hits until it is set to a new value or to nil.
[tracker set:kGAIScreenName value:@"About"];
// Send the screen view
[tracker send:[[GAIDictionaryBuilder createAppView] build]];
```

**Piwik**

```objective-c
[[PiwikTracker sharedInstance] sendViews:@"Home screen", @"About", nil];
```

Sending screen views (and events in general) is rather different in GA compared to the Piwik SDK. 

Regardless of the type of event your like to send in GA, you have to create a NSDictionary containing keys and values describing the type of event and its properties and values. It can difficult to understand what key-values to set and there is no compile-time support checking that all mandatory parameters have been provided. Luckily GA provide a dictionary builder with a higher level of abstraction hiding most of the complexity for normal developers. GA also allow you to set key-values on the tracker that will live across multiple sent events.

The Piwik SDK provide a much more straight forward way of sending screen views using a single method call taking all necessary parameters and no hidden state between sent events. One important difference is the recommendation to always report the full hierarchy of a reported screen view. In the example above the reported view screen is "Home screen -> About". This will greatly improve the organisation and viewing of the data in the Piwik web interface.

### Custom events

Events are a useful way to collect data about a user's interaction with interactive components of your app.

**Google Analytics**

```objective-c
id<GAITracker> tracker = [[GAI sharedInstance] defaultTracker];
// Create a dictionary using the builder to describe the custom event
[tracker send:[[GAIDictionaryBuilder createEventWithCategory:@"Picture" action:@"viewed" label:@"my_cat.png" value:nil] build]];    
```

**Piwik**

```objective-c
[[PiwikTracker sharedInstance] sendEventWithCategory:@"Picture" action:@"viewed" label:@"my_cat.png"];
```

The difference is that Piwik does not accept providing a value with the event. In GA the value is an optional parameters and is often not used.

### Exceptions and errors

Crash and exception measurement allows you to measure the number and type of crashes and exceptions that occur in your app

**Google Analytics**

```objective-c
id tracker = [[GAI sharedInstance] defaultTracker];
// Create a dictionary using the builder to describe the exception
[tracker send:[GAIDictionaryBuilder createExceptionWithDescription:@"Connection timout %d: %@", connectionError, errorDescription withFatal:NO] build];
```

**Piwik**

```objective-c
[[PiwikTracker sharedInstance] sendExceptionWithDescription:@"Ops, got and error" isFatal:NO];
```

GA support optional tracking of uncaught exceptions by installing a custom exception handler for your app. This is not yet supported by the Piwik SDK.

### Social interaction

Social interaction measurement allows you to measure a user's interactions with various social networks.

**Google Analytics**

```objective-c
id tracker = [[GAI sharedInstance] defaultTracker];
// Create a dictionary using the builder to describe the social interaction
NSString *targetUrl = @"https://developers.google.com/analytics";
[tracker send:[GAIDictionaryBuilder createSocialWithNetwork:@"Twitter" action:@"Tweet" target:targetUrl] build];  
```

**Piwik**

```objective-c
NSString *targetUrl = @"https://developers.google.com/analytics";
[[PiwikTracker sharedInstance] sendSocialInteraction:@"Tweet" target: targetUrl forNetwork:@"Twitter"];
```