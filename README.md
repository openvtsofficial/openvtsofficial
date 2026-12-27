[![Track Without Limits, Powered by You. Open VTS showing fleet locations on desktop and mobile.](https://github.com/openvtsofficial/virtual-dashcam/raw/main/docs/images/open-vts-live-fleet-tracking.png)](https://openvts.io/download)

# Open VTS · Self-hosted GPS tracking software

Run your fleet on your own server. **[Open VTS](https://openvts.io/)** brings live vehicle tracking, trip history, geofence alerts, fleet reports and video telematics together on one map.

A dispatcher can find the nearest van, replay a delivery stop and open the vehicle’s camera. If you run a tracking business, you can give each customer a branded app with access to their own fleet.

**Free for up to 50 vehicles, with no time limit.** Deploy on premises or in your cloud with Windows, Linux or Docker. You provide the server, trackers and connectivity.

[**Download Open VTS free →**](https://openvts.io/download) · [Check supported trackers](https://openvts.io/product/supported-devices) · [Compare plans](https://openvts.io/pricing)

## [Open VTS Mobile](https://github.com/openvtsofficial/openvts-application) · Android and iOS

Give dispatchers the fleet map on their phones. Tap a vehicle to check its last position, review today’s distance or replay a trip. Connect the app to your Open VTS server or customize the MIT-licensed Flutter source.

<p align="center">
  <a href="https://github.com/openvtsofficial/openvts-application"><img width="25%" alt="Android fleet map with running and stopped vehicles" src="https://github.com/openvtsofficial/openvts-application/raw/main/docs/images/open-vts-fleet-map.webp"></a>
  &nbsp;
  <a href="https://github.com/openvtsofficial/openvts-application"><img width="25%" alt="Vehicle details with distance, engine hours and trip replay" src="https://github.com/openvtsofficial/openvts-application/raw/main/docs/images/open-vts-vehicle-details.webp"></a>
  &nbsp;
  <a href="https://github.com/openvtsofficial/openvts-application"><img width="25.6%" alt="Open VTS fleet dashboard on iPhone" src="https://github.com/openvtsofficial/openvts-application/raw/main/docs/images/open-vts-iphone-dashboard.webp"></a>
</p>

[**GPS tracking application source code →**](https://github.com/openvtsofficial/openvts-application) · [Google Play](https://play.google.com/store/apps/details?id=com.openvts.app) · [App Store](https://apps.apple.com/in/app/open-vts/id6801566438)

## [Open VTS Studio](https://github.com/openvtsofficial/openvts-app-builder) · White-label app builder

Put your name, logo and colors on the mobile app without writing code. Set your own server address and preview the sign-in screen on Android and iPhone. Build an Android APK or App Bundle, or export the Flutter project for your developers.

[![Studio showing the branding controls and a live sign-in preview](https://github.com/openvtsofficial/openvts-app-builder/raw/main/docs/images/studio-branding.png)](https://github.com/openvtsofficial/openvts-app-builder)

[**Open the free app builder →**](https://studio.openvts.io/) · [Explore the Studio repository](https://github.com/openvtsofficial/openvts-app-builder)

## [Virtual GPS Device Farm](https://github.com/openvtsofficial/gps-device-virtual-farm) · GT06 simulator

Test your GPS tracking server before the hardware arrives. Start with four virtual trackers on a server you control. With the default settings, one moves and three stay parked. Verify all four on the map, then increase the load and check how quickly new positions appear.

[![Virtual GPS Device Farm with 40 connected GT06 trackers in a local test](https://github.com/openvtsofficial/gps-device-virtual-farm/raw/main/docs/images/gt06-live-test.png)](https://github.com/openvtsofficial/gps-device-virtual-farm)

[**Download the GPS simulator →**](https://github.com/openvtsofficial/gps-device-virtual-farm/releases/latest) · [See the 40-tracker test](https://github.com/openvtsofficial/gps-device-virtual-farm#gps-server-load-testing-with-40-virtual-trackers)

## [Virtual Dashcam](https://github.com/openvtsofficial/virtual-dashcam) · Android video telematics

Add a fifth vehicle to your demo with an Android phone. Register it with JT808, find its position on the map and request live JT1078 video from the rear or front camera. Use a trusted test network and a scene you have permission to record.

<p align="center">
  <a href="https://github.com/openvtsofficial/virtual-dashcam"><img width="49%" alt="Sample road view for a rear-facing phone camera" src="https://openvts.io/image/pages/video-telematics/road-demo-poster.webp"></a>
  <a href="https://github.com/openvtsofficial/virtual-dashcam"><img width="49%" alt="Sample cabin view for the front-facing camera" src="https://openvts.io/image/pages/video-telematics/cabin-view.webp"></a>
</p>

*Example views from Open VTS video telematics. Request channel 2 for the road and channel 1 for the cabin.*

[**Build the Android dashcam →**](https://github.com/openvtsofficial/virtual-dashcam/blob/main/SETUP.md) · [Explore video telematics](https://openvts.io/product/video-telematics)

## [Data Migration](https://github.com/openvtsofficial/data-migration) · Move your fleet history

Moving to a new Open VTS server? Rehearse a transfer between compatible PostgreSQL databases, sync missing rows or keep a local archive of selected records. Before switching clients, replay a familiar trip on the new server and compare the stops and times.

<p align="center">
  <a href="https://github.com/openvtsofficial/data-migration"><img width="49%" alt="Open VTS Migration checking telemetry during a dry run with test data" src="https://github.com/openvtsofficial/data-migration/raw/main/docs/images/open-vts-telemetry-dry-run.png"></a>
  <a href="https://github.com/openvtsofficial/data-migration"><img width="49%" alt="Local backup history showing new and edited rows in a test archive" src="https://github.com/openvtsofficial/data-migration/raw/main/docs/images/open-vts-backup-history.png"></a>
</p>

[**Download Data Migration →**](https://github.com/openvtsofficial/data-migration/releases/latest) · [Read the operator guide](https://github.com/openvtsofficial/data-migration/blob/main/GUIDE.md)

## Connect your first GPS tracker

Find your model in the [device directory](https://openvts.io/product/supported-devices). Prepare the SMS settings with [GPS Command Generator](https://openvts.io/free-tools/generate-device-commands). If the tracker stays offline, inspect incoming packets with [GPS Device Diagnostic](https://openvts.io/free-tools/gps-device-diagnostic).

The server download is an installable package. The mobile application source code is available separately on GitHub.

[**Download free GPS tracking software →**](https://openvts.io/download) · [All free tools](https://openvts.io/free-tools) · [Talk to Open VTS](https://openvts.io/company/contact-us)
