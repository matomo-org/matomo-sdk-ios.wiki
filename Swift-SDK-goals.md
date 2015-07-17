## Goals

* Modular design 
* Convention over configuration, keep the number of config options down. Allow the user to "extend"
* Thread safe
* 100% unit test coverage
* No mandatory dependencies to other frameworks
* Promote customer variable functionality (extremely powerful, not user enough in analytics)

## Design

Store and forward.

Separate the implementation into:
* `Tracker API` - public API
* `Storage` - temporary store events. Implement an in-memory and persistence implementation
* `Dispatcher` - send events to the Piwik Server. Implement an NSURLSession, console printer, maybe Alamofire. Maybe provide a simple service that can run locally receiving tracking events and displaying for testing and QA purpose (it can be difficult to test that you generate the events in all the right places)
* `Protocol builder` TBD - Builds the request data that should be sent to the Piwik Server. Support versioning. Allow user to instantiate older versions of the protocol to be backwards compatible if the protocol change with newer versions of the Piwik Server

Other:
* No singletons
* Look into supporting react frameworks