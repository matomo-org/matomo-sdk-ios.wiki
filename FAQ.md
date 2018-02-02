# Frequently asked questions

## In the backend devies are just shown as "Apple iPhone". How do I get more information such as specific device or OS version?

Matomo automatically extracts some information from the User Agent. This is how it knows it was an "Apple iPhone". If you want to add more detail you can use the [Custom Dimension](https://github.com/matomo-org/matomo-sdk-ios#custom-dimension) feature. To do that, you have to [add these custom dimensions in the backend](https://matomo.org/docs/custom-dimensions/) and then set them in your application using the `set(value:forIndex)` function. The index references your configured custom dimension in the backend.

```Swift
let application = Application.makeCurrentApplication()
let device = Device.makeCurrentDevice()
MatomoTracker.shared.set(value: device.osVersion, forIndex: 1)
MatomoTracker.shared.set(value: device.humanReadablePlatformName ?? device.platform, forIndex: 2)
MatomoTracker.shared.set(value: application.bundleShortVersion ?? "unknown", forIndex: 3)
```