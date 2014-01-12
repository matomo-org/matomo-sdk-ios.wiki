Before you add the Piwik SDK to you app to need to setup access to a Piwik server for testing and integration purpose. 

This can be done in many different ways:
* Asking the IT departments to install
* Maybe its provided by your customer 
* You can go for a hosted solution
* But probably most of the times you will install the server locally on your computer

This guide will take you through the steps to setup the Piwik server locally on you computer.

### Install the Piwik server

1. Make sure your computer meet the Piwik minimum [installation requirements](http://piwik.org/docs/requirements), you need a Web server, MySQL and PHP. If you are using Mac, this [excellent tutorial](http://coolestguidesontheplanet.com/get-apache-mysql-php-phpmyadmin-working-osx-10-9-mavericks/) will go through all the necessary steps to get you up and running on OSX Maverick.

2. Download and install the Piwik server by following these [simple instructions](http://piwik.org/docs/installation). Make sure you remember or jolt down the Piwik user and password as you will need it later to access the Piwik web interface.

### Create tracking website

3. Create a website in the Piwik server that will be used for tracking all your apps activities. Go to Settings -> Websites -> Add new website and fill in the [necessary configuration data](http://piwik.org/docs/manage-websites).

4. Record the site id generated when you created the website. The id will be in the first column (ID) of the website details.

5. Record the [user authentication token](http://piwik.org/faq/general/#faq_114), it will be needed to grant access to some of the tracking features like dispatching events in bulk mode. The authentication token can be found in API -> User Authentication. Please note that changing you Piwik password will also generate a new authentication token (be careful about this).

Your Piwik server should now be ready to start recording tracking requests and you should have the site id and authentication token needed to configure the iOS SDK.

I would recommend creating different two different tracking websites in Piwik:
* website used for development, integration and testing 
* website used for for production purpose only. 
This way you will avoid polluting your app statistics after you released your app in App Store.

*Add example code*

### Add the SDK to you app

*TBD*