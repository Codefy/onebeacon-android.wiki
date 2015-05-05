# OneBeacon Android SDK

## Setup
Easiest way to get started is to make a copy of one of the included samples and then modify it to your needs. If you have an existing project you can just update your build.gradle to also include the OneBeacon android library, like in the samples.

## Create a new project
You will need to create a new application using the OneBeacon cloud console, so you can get your own app identifier. Login into the [developer console](http://onebeacon.io/app/#/) and create a new project. Make sure to go into the Settings to see your app ID and to include the correct Android app package name, and also your package signature hashes (for both the debug and release modes).

## Update AndroidManifest.xml to include your app ID
Change the corresponding value for the `<meta-data android:name="io.onebeacon.appKey" android:value="@string/beacons_app_id" />` to your own application ID.

## Initialize the library
If you plan to use the cloud functionality for real-time beacon meta-data updates you need to initialize the library when your application starts, providing a context (e.g. the current Application, Activity or Service instance):
`OneBeacon.init(this);`

## Using a beacon monitor
You can create a beacon monitor like this:
`private Monitor mBeaconsMonitor = null;
...
mBeaconsMonitor = OneBeacon.createMonitor()
   .setBeaconListener(mBeaconListener)
   .setScanListener(mScanListener)
   .start(context);`

The callbacks might be implemented as such:
`/** All ranged beacons **/
private Set<Beacon> mBeacons = new HashSet<>();
BeaconListener mBeaconListener = new BeaconListener() { 
    @Override
    public void onBeaconEvent(Beacon beacon, int flags) {
        if (flags == FLAG_REMOVED) {
            mBeacons.remove(beacon);
        }
        else {
            if (mBeacons.add(beacon)) {
                // new beacon
            } else {
                // updated beacon
            }
        }
    }
}

ScanListener mScanListener = new ScanListener() {
   @Override
   public void onScanStateChanged(int i, int i1) {
        if (ScanState.STATE_STOPPED == scanState) {
            // scan if off
            if (0 != (flags & ScanListener.FLAG_BLUETOOTH)) {
                // Bluetooth was turned off
            }
        }
        else {
            // scan started
        }
   }
}`

## Using the beacons
Each time a beacon is ranged yoour callback will receive a Beacon object. You can look into the properties of this object to get all the beacon details that you need: proximity, type, name, last seen time, estimated distance, etc.
To get specific properties for a beacon type, cast the object to that type. For example:
`    if (beacon.getType() == Beacon.TYPE_APPLE_IBEACON) {
        Apple_iBeacon iBeacon = (Apple_iBeacon) beacon;
        int maj = iBeacon.getMajor();
        int min = iBeacon.getMinor();
        UUID uuid = iBeacon.getPrettyUUID();
    }
`

## One step further - real-time beacon meta-data!
This is where the real fun begins! To make your beacons much smarter than some dumb devices that sit around, you can attach real-time data to each one. Using the cloud platform you can add your own data. For the moment this is done using the developer console, but a REST API will be available soon.

To use this functionality in your project, you must add a new listener, this time for the Cloud beacon events:
`OneBeacon.getCloud().addListener(mCloudListener);
CloudListener mCloudListener = new CLoudListener() {
    @Override
    public void onPrepareEvents(AppBeaconEvents appBeaconsEvent) {

    }

    @Override
    public void onAppBeaconEvent(AppBeacon appBeacon, int flags) {
        if (flags == FLAG_REMOVED) {
            // signals that this beacon was internally removed, you should do that too
        }
        else {
            // an app beacons has been ranged!
        }
    }
}`

So now you will receive a callback each time an AppBeacon was detected. The difference is that an AppBeacon was associated specifically to your project, either by you or automatically, if you chose so in the Beacons settings of your cloud project.

To listen for changes of an AppBeacon data, attach to the root of the beacon's data:
`appBeacon.getData().addListener(new DataRefListener() {
	@Override
	public void onValueChanged(DataRef dataRef) {
		Log.d("MyApp", "value changed for " + dataRef);
	}

	@Override
	public void onChildAdded(DataRef dataRef, DataRef child) {
		Log.d("MyApp", "child added for " + dataRef + " child: " + child);

		// depending on your needs, catch events for child data changes
		// child.addListener(mChildListener);
	}

	@Override
	public void onChildRemoved(DataRef dataRef, DataRef child) {
		Log.d("MockApp", "child removed for " + dataRef + " child: " + child);
	}
});`

## Real-time beacon data changes
Each time your users will detect a beacon, and that beacon is attached to your project, the data for that beacon will be received by all users around that beacon. However, this is no just a one-time thing. While users are around that beacon, if you change (add, update, or delete) your data for that beacon, all users will instantly receive the new data. This allows you to build real-time applications using the same beacons, but changing their data on the fly.

Good luck!