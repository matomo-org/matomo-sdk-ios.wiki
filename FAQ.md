# Frequently asked questions

## In the backend devies are just shown as "Apple iPhone". How do I get more information such as specific device or OS version?

**Update: Starting in version 5.2 the Matomo iOS SDK updates the default User Agent, so that instead of just "Apple iPhone" it automatically sets the `device.humanReadablePlatformName` so there is no need to add a Custom Dimension in order to track the specific device.**

Matomo automatically extracts some information from the User Agent. This is how it knows it was an "Apple iPhone". If you want to add more detail you can use the [Custom Dimension](https://github.com/matomo-org/matomo-sdk-ios#custom-dimension) feature. To do that, you have to [add these custom dimensions in the backend](https://matomo.org/docs/custom-dimensions/) and then set them in your application using the `set(value:forIndex)` function. The index references your configured custom dimension in the backend.

```Swift
let application = Application.makeCurrentApplication()
let device = Device.makeCurrentDevice()
MatomoTracker.shared.set(value: device.humanReadablePlatformName ?? device.platform, forIndex: 2)
MatomoTracker.shared.set(value: application.bundleShortVersion ?? "unknown", forIndex: 3)
```