![Iterable logo](https://raw.githubusercontent.com/Iterable/swift-sdk/master/images/Iterable-Logo.png "Iterable Logo")

[![License](https://img.shields.io/github/license/Iterable/swift-sdk)](https://opensource.org/licenses/MIT)
[![codecov](https://codecov.io/gh/Iterable/iterable-swift-sdk/branch/master/graph/badge.svg?token=0UoacOYS0G)](https://codecov.io/gh/Iterable/iterable-swift-sdk)
[![Carthage compatible](https://img.shields.io/badge/Carthage-compatible-4BC51D.svg?style=flat)](https://github.com/Carthage/Carthage)


# Iterable's iOS SDK

[Iterable](https://www.iterable.com) is a growth marketing platform that helps
you to create better experiences for—and deeper relationships with—your
customers. Use it to send customized email, SMS, push notification, in-app
message, web push notification campaigns to your customers.

This SDK helps you integrate your iOS apps with Iterable.

## Supported iOS versions

Iterable's iOS SDK supports iOS 10 and higher.

## Installation

For installation instructions, read [Iterable's iOS SDK](https://support.iterable.com/hc/articles/360035018152).

- **Swift Package Manager** is the recommended way to install the SDK. Add
  `https://github.com/Iterable/iterable-swift-sdk` as a package dependency.
- **CocoaPods** is deprecated. CocoaPods trunk became read-only on December 2,
  2026, so `6.7.5` is the last version of `Iterable-iOS-SDK` and
  `Iterable-iOS-AppExtensions` available from trunk. Existing installs keep
  working, but later versions are available only through Swift Package
  Manager, Carthage, and GitHub releases.
  To migrate, remove the Iterable pods from your `Podfile`, run `pod install`,
  and add the Swift package (the `IterableSDK` product to your app target and
  `IterableAppExtensions` to your Notification Service Extension).
- **Carthage** users should add `github "Iterable/iterable-swift-sdk"` to their
  `Cartfile` and build XCFrameworks from source with
  `carthage update --use-xcframeworks --no-use-binaries --platform iOS`.
  Without `--no-use-binaries`, Carthage downloads the prebuilt release assets
  and installs only `IterableAppExtensions`, not `IterableSDK`. On Xcode 27, read
  [Carthage troubleshooting](https://support.iterable.com/hc/articles/360035392251#carthage-troubleshooting)
  for a deployment target workaround.

## Features

To learn more about various SDK features, read:

- [Identifying the User](https://support.iterable.com/hc/articles/360035402531)
- [Updating User Profiles](https://support.iterable.com/hc/articles/360035402611)
- [Tracking Events](https://support.iterable.com/hc/articles/360035395671)
- [Setting up iOS Push Notifications](https://support.iterable.com/hc/articles/115000315806)
- [Advanced iOS Push Notifications](https://support.iterable.com/hc/articles/360035451931)
- [In-App Messages on iOS](https://support.iterable.com/hc/articles/360035536791)
- [Setting up Mobile Inbox on iOS](https://support.iterable.com/hc/articles/360039137271)
- [Customizing Mobile Inbox on iOS](https://support.iterable.com/hc/articles/360039091471)
- [iOS Universal Links](https://support.iterable.com/hc/articles/360035496511)
- [Deep Links in Push Notifications](https://support.iterable.com/hc/articles/360035453971)
- [Embedded Messages with Iterable's iOS SDK](https://support.iterable.com/hc/articles/23061840746900)
- [Unknown User Activation: Developer Docs](https://support.iterable.com/hc/sections/40078809116180)

## Sample projects

For sample code, take a look at the following projects:

- [Swift](https://github.com/Iterable/swift-sdk/blob/master/sample-apps/swift-sample-app)
- [Objective-C](https://github.com/Iterable/swift-sdk/blob/master/sample-apps/objc-sample-app)
- [Inbox Customization](https://github.com/Iterable/swift-sdk/tree/master/sample-apps/inbox-customization)

## Release notes, support and troubleshooting

Release notes:

- [Release Notes - Iterable's iOS SDK](https://support.iterable.com/hc/articles/360027798391) -
  Release notes for significant updates to the SDK. Also, information about 
  deprecation dates and support windows.
- [GitHub — Releases](https://github.com/Iterable/swift-sdk/releases) -
  This repository's **Releases** page. Release notes for all versions of the SDK.

Support policies:

- Iterable's [SDK Support Policy](https://support.iterable.com/hc/articles/360046136171)

Troubleshooting:

- [Testing and Troubleshooting Iterable's Mobile SDKs](https://support.iterable.com/hc/articles/360035392251)
- [Frequently Asked Questions](https://support.iterable.com/hc/articles/360035624191) 
  for mobile developers integrating with Iterable

Questions? Talk to your customer success manager.

## License

This SDK is released under the MIT License. For more information, see [LICENSE](LICENSE.md).

## Want to contribute?

This library is open source, and we will look at issue reports and pull requests.
See [CONTRIBUTING](CONTRIBUTING.md) for more information.
