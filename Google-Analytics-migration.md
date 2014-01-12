This guide provide useful information for developers looking at migrating their iOS apps from Google Analytics (GA) to Piwik. The Piwik and GA SDK support the same features and use the same terminology in many areas, but there are also some unique differences.

## Getting started

Before you start migrating your code you need to setup access to a Piwik server for testing and integration purpose. This can be done in different ways - asking the IT departments to install, provided by your customer or using a hosted version. But probably most times you will go for installing an instance locally on your computer.

1. Make sure your computer meet the Piwik minimum [installation requirements](http://piwik.org/docs/requirements). 
You need a Web server, MySQL and PHP running on your computer. If you are using Mac, this [excellent tutorial](http://coolestguidesontheplanet.com/get-apache-mysql-php-phpmyadmin-working-osx-10-9-mavericks/) will go through all the necessary steps to get you up and running on OSX Maverick.

2. Download and install the Piwik server by following these [simple instructions](http://piwik.org/docs/installation). Make sure you remember or jolt down the Piwik user and password as you will need it later to access the Piwik web interface to verify your integration.

3. Create a website in the Piwik server.
