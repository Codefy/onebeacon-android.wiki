# OneBeacon Android SDK

## Setup
Easiest way to get started is to make a copy of one of the included samples and then modify it to your needs. If you have an existing project you can just update your build.gradle to also include the OneBeacon android library, like in the samples.

## Create an app
You will need to create a new application using the OneBeacon cloud console, so you can get your own app identifier. Login into the [developer console](http://onebeacon.io/app/#/) and create a new project. Make sure to go into the Settings to see your app ID and to include the correct Android app package name, and also your package signature hashes (for both the debug and release modes).

## Update AndroidManifest.xml to include your app ID
Change the corresponding value for the [code]<meta-data android:name="io.onebeacon.appKey" android:value="@string/beacons_app_id" />[/code] to your own application ID.

## 