This guide provide useful information for developers looking at migrating their iOS apps from Google Analytics (GA) to Piwik. The Piwik and GA SDK support the same features and use the same terminology in many areas, but there are also some unique differences.

## Getting started

Before you start migrating your code you need to setup access to a Piwik server for testing and integration purpose. This can be done in different ways - asking the IT departments to install, provided by your customer or using a hosted version. But probably most times you will go for installing an instance locally on your computer.

1. Make sure your computer meet the Piwik minimum [installation requirements](http://piwik.org/docs/requirements). You need a
* Web server
MySQL
PHP
