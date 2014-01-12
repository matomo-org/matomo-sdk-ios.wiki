This guide provide useful information for developers looking at migrating their iOS apps from Google Analytics (GA) to Piwik. The Piwik and GA SDK support the same features and use the same terminology in many areas, but there are also some unique differences.

## Getting started

Before you start migrating your code you need to setup access to a Piwik server for testing and integration purpose. This can be done in different ways - asking the IT departments to install, provided by your customer or using a hosted version. But probably most of the times you will install the server locally on your computer.

1. Make sure your computer meet the Piwik minimum [installation requirements](http://piwik.org/docs/requirements), you need a Web server, MySQL and PHP. If you are using Mac, this [excellent tutorial](http://coolestguidesontheplanet.com/get-apache-mysql-php-phpmyadmin-working-osx-10-9-mavericks/) will go through all the necessary steps to get you up and running on OSX Maverick.

2. Download and install the Piwik server by following these [simple instructions](http://piwik.org/docs/installation). Make sure you remember or jolt down the Piwik user and password as you will need it later to access the Piwik web interface.

3. Create a website in the Piwik server that will be used for tracking all your apps activities. Go to Settings -> Websites -> Add new website and fill in the [necessary configuration data](http://piwik.org/docs/manage-websites).

4. Record the site identity generated when you created the website. It will be in the first column (ID) of the website details.

5. Record the [user authentication token](http://piwik.org/faq/general/#faq_114), it will be needed to grant access to some of the tracking features like dispatching events in bulk mode. The authentication token can be found in API -> User Authentication.

Your Piwik server should now be ready to start recording tracking requests and you should have the site id and authentication token needed to configure the iOS SDK.

I would recommend creating different two different tracking websites in Piwik - one used for development, integration and testing and a second one for production purpose. This way you will avoid polluting your app statistics after you released your app in App Store.