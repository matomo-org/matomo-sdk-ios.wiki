This guide provide useful information for developers looking at migrating their iOS apps from Google Analytics (GA) to Piwik. 

The Piwik and GA SDK support the same features and use the same terminology in many areas, but there are also some unique differences. The sections below will show you how to match each GA feature to the appropriate Piwik feature and method call.

### Overview

| Feature | Piwik SDK | GA SDK |
| ------- | :---------: | :------: |
| [Tracker configuration](Google-Analytics-migration-guide#tracker-configuration) | X | X |
| [Screen views](Google-Analytics-migration-guide#screen-views) | X | X |
| [Custom events](Google-Analytics-migration-guide#custom-events) | X | X |
| [Exceptions and errors](Google-Analytics-migration-guide#exceptions-and-errors) | X | X |
| [Social interaction](Google-Analytics-migration-guide#social-interaction) | X | X |
| [Sessions](Google-Analytics-migration-guide#sessions) | X | X |
| Searches | X |   |
| Goal tracking | X |   |
| [Custom dimensions & metrics](Google-Analytics-migration-guide#custom-dimensions-and-metrics) | partly | X |
| Ecommerce | planned | X |
| Campaigns | planned  | X |
| User timings | planned | X |

### Tracker configuration

Locate the place where the tracker is initialised, most probably in the `AppDelegate`.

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

The main difference is that GA support multiple trackers within the same app while the Piwik SDK support a singleton tracker for all events. Another difference is that GA apply some configuration options on the common GA instance while others are set on individual trackers.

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

Regardless of the type of event your like to send in GA, you have to create a NSDictionary containing keys and values describing the type of event and its properties and values. It can sometimes be difficult to understand what key-values to set and there is no compile-time support checking that all mandatory parameters have been provided. Luckily GA provide a dictionary builder with a higher level of abstraction hiding most of the complexity for normal developers. GA also allow you to set key-values on the tracker that will live across multiple events.

The Piwik SDK provide a much more straight forward way of sending screen views using a single method call taking all necessary parameters and no hidden state between events. One important difference is the recommendation to always report the full hierarchy of a reported screen view. In the example above the reported view screen is "Home screen -> About". This will greatly improve the organisation and viewing of the data in the Piwik web interface.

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

The difference is that Piwik does not support providing a value with the event. In GA the value is an optional parameters and is often not used.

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

### Sessions

A session represents a single period of user interaction with your app.

**Google Analytics**

```objective-c
id tracker = [[GAI sharedInstance] defaultTracker];

// Start a new session. The next hit from this tracker will be the first in a new session.
[tracker set:kGAISessionControl value:@"start"];

// End a session. The next hit from this tracker will be the last in the current session.
[tracker set:kGAISessionControl value:@"end"];
```

**Piwik**

```objective-c
// Start a new session when the next event is sent
[PiwikTracker sharedInstance].sessionStart = YES;
```

You can create a new session manually from within the app or let the SDK handle session creation based on the duration your app is kept in the background.

### Custom dimensions and metrics

Custom dimensions enable the association of metadata with events providing advanced visualisation and reporting. Head over to [Piwik for a detailed explanation](http://piwik.org/docs/custom-variables/).

**Google Analytics**

```objective-c
id tracker = [[GAI sharedInstance] defaultTracker];
// Set the custom dimension value on the tracker using its index.
[tracker set:[GAIFields customDimensionForIndex:1] value:@"Premium user"]
[tracker set:kGAIScreenName value:@"Home screen"];
// Send the custom dimension value with a screen view.
// Note that the value only needs to be sent once, so it is set on the Map, not the tracker.
[tracker send:[[[GAIDictionaryBuilder createAppView] set:@"premium" forKey:[GAIFields customDimensionForIndex:1]] build]];
```

**Piwik**

```objective-c
// TBD
```

GA introduced custom dimensions and metrics as a replacement for the older custom variables feature. GA require that you create and configure your custom variable in the GA web interface before they can be used from your app. A total of 20 dimensions and metrics can be defined with a free GA account. GA support three different scopes - user, session and page.

Piwik implement support for a maximum of five custom variables. They do not have to be defined in Piwik web interface before they can be used. Piwik support two different scopes - session and page.

The Piwik SDK version 2.5.2 will automatically send two custom variables with your events - the app name and version. There is right now no public methods in the SDK for setting your own customer variables, this will be added in a future release.