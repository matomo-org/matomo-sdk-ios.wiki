Before you can implement and start reporting analytics from your app you need to setup access to a Piwik server for testing and integration purpose. 

This can be done in a few different ways:
* Asking the IT departments to install the server
* Maybe its provided by your customer
* Go for a hosted solution
* Install the server locally on your computer

This guide will take you through the steps to setup the Piwik server locally on your computer and configure the SDK in your app.

### Install the Piwik server

Make sure your computer meet the minimum [installation requirements over at Piwik](http://piwik.org/docs/requirements). You need a web server, MySQL and PHP.    
This excellent [tutorial by Neil Gee](http://coolestguidesontheplanet.com/get-apache-mysql-php-phpmyadmin-working-osx-10-9-mavericks/) will go through all the necessary steps to get you up and running on OSX Maverick.

Download and install the Piwik server by following these simple [installation instructions over at Piwik](http://piwik.org/docs/installation).     
Make sure you remember or jolt down the Piwik username and password as you will need it later to access the Piwik web interface.

### Create a tracking website

Create a website in the Piwik server that will be used for tracking all your apps activities. Go to "Settings -> Websites -> Add a new website" and fill in the necessary [configuration data](http://piwik.org/docs/manage-websites) described by the Piwik team.

Record the site id generated when you created the website. The id will be in the first column (ID) of the website details.

Record the [user authentication token](http://piwik.org/faq/general/#faq_114), it will be needed to grant access to some of the tracking features like dispatching events in bulk mode. The authentication token can be found in the "API" tab. Please note that changing your Piwik password will also generate a new authentication token (be careful about this).

Your Piwik server is now installed and ready to start recording analytics. You also should have the site id and authentication token needed to configure the iOS SDK.

### Add the SDK to your app

If you are using CocoaPods add the line below to your `Podfile`

```
pod PiwikTracker
```

Update your Xcode project workspace

```
pod install --verbose
```

If you are currently not using CocoaPods in your project, well it is probably about time you start. Check out this great [guide at Ray Wenderlich](http://www.raywenderlich.com/12139/introduction-to-cocoapods) to get you going (well worth the time invested).

Everything is now ready to start writing some code:
* The Piwik server is installed
* You have created a website for tracking your app activities and have the site id and authentication token
* The Piwik tracker SDK has been added to your project

### Configure the Piwik SDK

Before you can start sending events to the Piwik server you must initialise and configure the tracker. This is best done in your app `AppDelegate` class.

```objective-c
static NSString * const PiwikServerURL = @"http://localhost/~mattias/piwik/";
static NSString * const PiwikSiteID = @"1";
static NSString * const PiwikAuthenticationToken = @"5d8e854ebf1cc7959bb3b6d111cc5dd6";

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {  

  [PiwikTracker sharedInstanceWithBaseURL:[NSURL URLWithString:PiwikServerURL] siteID: PiwikSiteID authenticationToken: PiwikAuthenticationToken];  

}
```

*Make sure you set the Piwik server url, site id and authentication token to the values provided during the installation steps above.*

**Note!** The parameter encoding changed between Piwik server 1.X and 2.X. If you are running Piwik server 2.X make sure you are using minimum SDK version 2.5.2. More information can be found [here](https://github.com/piwik/piwik-sdk-ios#bulk-dispatching).

The SDK provide additional configuration options for the tracker. The default values should be the best option for most developers. Please check the [API documentation at Github](http://piwik.github.io/piwik-sdk-ios/docs/html/index.html) for more details on how to fine-tune the tracker.

The tracker is now running in your app and knows where to send your analytics, time to finally add events.

### Start tracking screen views

Piwik and the SDK support several different types of events:

| Event type | Description |
| --- | --- |
| Screen views | Screen views represent content the user is viewing in your app. Tracking screen views will allow you to measure what content is most viewed  |
| Events| Custom events are used to collect users interaction with components and features in the app. For example users signing up for news letters or watching a move |
| Social interaction | Use social interactions to measure users interaction with various social networks - likes, shares and comments |
| Site search | Measure the most used keywords to search content in your app |
| Goal conversion | Measure progress towards a set goal by assigning a monetary value to user actions, e.g. signing up for news letters, performing a purchase etc |
| Errors and exceptions | Track your apps performance by measuring errors and exceptions in your app |

To start tracking screen views add the following code to your controllers. 

```objective-c
- (void)viewDidAppear:(BOOL)animated {
  // Track screen views in your view controllers
  // Recommendation: track the full hierarchy of the screen, e.g. screen/view1/view2/currentView
  [[PiwikTracker sharedInstance] sendViews:@"view1", @"view2", self.title, nil];
}
```

The recommendation is to include the full view name hierarchy when reporting screen views. This will greatly improve the organisation and readability in the Piwik server web interface when analysing the statistics later on.

Please consider what controller life-cycle method you use for tracking screen views. Using `viewDidLoad` or `viewDidAppear` could greatly affect how many screen views are reported.

A fully working [iOS and OSX demo project is provided on Github](https://github.com/piwik/piwik-sdk-ios/tree/master/PiwikTrackeriOSDemo), using and demonstrating all the available features in the SDK.

### Separate tracking for Test and Production

I would recommend creating at least two different tracking websites - one website used for development, integration and testing and a second website used for production purpose only. This way you will avoid polluting your app statistics after you released your app in the App Store.

This can be achieved in many different ways depending on how your project is setup. Maybe the most simple option is to check if DEBUG is defined and configure your Piwik tracker differently in your code:

```objective-c
static NSString * const PiwikTestServerURL = @"http://localhost/~mattias/piwik/";
static NSString * const PiwikTestSiteID = @"1";
static NSString * const PiwikTestAuthenticationToken = @"5d8e854ebf1cc7959bb3b6d111cc5dd6";

static NSString * const PiwikProductionServerURL = @"http://someserver.com/piwik/";
static NSString * const PiwikProductionSiteID = @"23";
static NSString * const PiwikProductionAuthenticationToken = @"1a3e854ebf1cc7f59bb3b6d123cc7aa5";

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {

#ifdef DEBUG  
  [PiwikTracker sharedInstanceWithBaseURL:[NSURL URLWithString:PiwikTestServerURL] siteID:PiwikTestSiteID authenticationToken:PiwikTestAuthenticationToken];  
#else
  [PiwikTracker sharedInstanceWithBaseURL:[NSURL URLWithString:PiwikProductionServerURL] siteID:PiwikProductionSiteID authenticationToken:PiwikProductionAuthenticationToken];
#endif

  return YES
}
```
This [post at Stack Overflow](http://stackoverflow.com/questions/9063100/xcode-ios-how-to-determine-whether-code-is-running-in-debug-release-build) will shown additional details how to configure this in Xcode.

A better way would probably be to let the build system inject the configuration values at build time and set the actual values as environment variables, either in Xcode directly or in a build script. This is not in scope for this guide.

If your app support multiple build targets and you need to separate the analytics data for each target, consider creating a .plist file for each target containing the Piwik configuration data. Make sure you include the correct .plist file for each target, read the file at app start and use the configuration data to initialise the tracker.