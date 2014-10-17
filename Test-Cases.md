This section lists the necessary test cases to run to cover all functionality. 

**Events**

* Screen view with hierarchal screens names
* Custom event
* Exception
* Social interaction
* Goal
* Search
* Transaction
* Campaign

**Configuration**

* Debug mode
* Disable prefixing
* Enable optout
* Set sample rate to 50%
* Session timeout to 10 seconds
* Set Dispatch timer to 10 seconds
* Set number of events per batch request to 2
* Custom variables
* Set User ID

**Dispatch**

* Track one event before dispatch
* Track two or more events before dispatch
* Track more events then dispatched in one single request (default 20)
* Dispatch on timer
* Dispatch after each event
* Dispatch manually
* Test NSURLSession dispatcher
* Test AFNetworking2 dispatcher

**Session and visits**

* New visit (restart the app)
* New visitor (clean simulator and rester the app)
* New session

**Location information**

* Reset simulator, change country/language setting in the app, run the app
* ~~Enable location information~~
