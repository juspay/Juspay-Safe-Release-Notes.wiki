# Release Notes for JusPay Safe

This wiki contains a brief note on the releases, which may not be included in the integration docs. It also contains change information, on what bugs have been fixed, and what features have been added in the current version.

* [v1.0.7](#v107)
* [v0.6.25.3](#v06253)
* [v0.6.25.2](#v06252)
* [v0.6.25.1](#v06251)
* [v0.6.25](#v0625)
* [v0.6.24](#v0624)
* [v0.6.23.3](#v06233)
* [v0.6.23.2](#v06232)
* [v0.6.23.1](#v06231)
* [v0.6.23](#v0623)
* [v0.6.22](#v0622)
* [v0.6.21.1](#v06211)
* [v0.6.21](#v0621)
* [v0.6.20](#v0620)

## v1.0.7
+ Integration Revamping
+ Marking legacy integration as deprecated
+ Added Rupay Support
+ Custom Branding via JuspayPaymentsCallback
+ Workaround for Chrome/Webview crash during update android bug
+ Adding prefetch for proactive asset updates
+ Internal code revamp
+ MPIN Support
+ SDK size reduction
+ Sending real-time insights for quick analytics

## v0.6.25.3
+ Bug fixes
+ OTP Receiver enhancements

## v0.6.25.2
+ Sending "realtime" analytics with "sessionInfo" on Broswer Close Callback.
+ OTP Reader enhancements

## v0.6.25.1
+ Bug fixes

## v0.6.25
+ clearCookies are `false` by default.
+ Adding `JuspaySafeBrowser.performLogout` to enable user profile
+ AES encryption with keystore for saving customer id, in API 23 and above devices.

## v0.6.24

+ Updating certificates for SSL issue on webview 53, 54
+ Javascript API updates on Android version 19 and above
+ Enhanced performance of Reload Dialog 
+ Smart Waiting Dialog Dismissal
+ Overall stability enhancements

## v0.6.23.3

+ Critical bug fixes

## v0.6.23.2

+ Adding merchant callbacks: onSessionCreated and onSessionRegistered

## v0.6.23.1

+ Stability enhancements

## v0.6.23

+ Html5 offline caching enabled
+ Making READ_PHONE_STATE permission on Android 23 and above optional.
+ Otp Detection logic update
+ Reload Dialog performance enhancement
+ Bug fixes

## v0.6.22

+ Storing the customer id using Android KeyStore RSA Encryption.
+ Using v1-certificates verification logic for JuspayTrustManager.
+ Bug fixes

## v0.6.21.1 (Deprecated)

+ Adding an option to close the browser from Juspay Javascript for the merchants who need the final URL to be loaded and then closed.

## v0.6.21

+ Memory leak free builds for Activity-Based Integration.
+ Added onWebViewReady() callback in BrowserCallback to provide to webview in activity based integration.
+ onPageStarted() and endUrlReached() callback methods of BrowserCallback also now return WebView instance.

## v0.6.20

+ Performance enhancements (w.r.t latency)
+ Memory leak free builds for Fragment-Based Integration
+ Dropout analyzer callback added