# App Review resubmission: GPS Uniguard 2.4.1 (9)

Two parts: the text for **App Review Information > Notes**, and the script for the screen recording. Fill every `<<...>>` before submitting.

## 1. Notes field (paste into App Store Connect, under 4000 characters)

```
APP PURPOSE AND AUDIENCE
GPS Uniguard is a client app for the GPS tracking platform operated by Uniguard at https://gps.uniguard.co.id (built on the open-source Traccar server). It is for fleet managers, business owners and families who have GPS trackers installed on vehicles or assets. It shows where each tracked device is right now, replays past trips, and sends push notifications when a device enters or leaves a zone, goes online or offline, starts moving or stops. The value: customers see and react to their vehicles and assets from their phone instead of a desktop.

HOW THE APP IS BUILT
The app is a Flutter app that shows the platform's web interface inside a web view, so the map and reports are the same as on the web. It adds native features the web version cannot offer on iPhone: push notifications through Firebase and APNs that open the related event inside the app, a login token kept in the iOS Keychain and unlocked with Face ID, native location and camera permissions, and links that open the app directly.

ACCOUNTS
Accounts are created by the platform administrator for Uniguard customers. The app has no sign-up screen, so there is no in-app account creation. The app has no user-generated content, no social features, no in-app purchases and no paid content.

DEMO ACCOUNT (read-only, with sample devices and history)
Server: https://gps.uniguard.co.id (the app opens it automatically)
Email: <<demo email>>
Password: <<demo password>>

HOW TO USE THE MAIN FEATURES
1. Launch the app and sign in with the demo account above.
2. Map: the main screen shows all devices on the map. Tap a device marker or the device list to see its status, speed and last update.
3. Replay: open Reports > Route (or Replay), pick a device and a date range, and tap Show to see the trip on the map.
4. Notifications: tap Settings > Notifications to see the alert types. Allow notifications when asked; the demo device triggers alerts such as online/offline and geofence events.
5. Sign out: Account/Settings menu > Logout.

PERMISSIONS (each used only for the purpose shown in its prompt)
- Location (While Using): shows the user's own position on the map.
- Notifications: alerts about the user's devices.
- Camera: scanning a QR code.
- Face ID: protects the saved login so it opens only after biometric success.

EXTERNAL SERVICES
- Uniguard GPS platform (Traccar-based server, https://gps.uniguard.co.id): authentication, device data, maps data, reports.
- Firebase Cloud Messaging (Google): push notifications.
- Firebase Crashlytics (Google): crash reports.
- Apple Push Notification service.
No payment processors, no AI services, no advertising.

REGIONS
The app works the same in every region. The map data and device list depend only on the devices attached to the signed-in account.

REGULATED CONTENT
The app does not operate in a regulated industry and contains no third-party protected material.

SCREEN RECORDING
A recording made on a physical iPhone running the latest iOS, from app launch through login, the map, a trip replay, notification settings and logout, is attached in the Attachment field of App Review Information.
```

## 2. Screen recording flow

Record on a physical iPhone on the latest iOS (Control Center > Screen Recording, microphone off). Install the build from TestFlight, not a debug build. Aim for 2 to 3 minutes. Delete the app first so the recording starts from a fresh launch and the permission prompts show.

1. **Launch**: from the home screen, tap the GPS Uniguard icon. Show the launch.
2. **Login**: the login page of the platform loads. Type the demo email and password, tap Login.
3. **Permissions**: when prompted, tap **Allow While Using App** for location and **Allow** for notifications. If Face ID is offered to save the login, accept it and authenticate.
4. **Map**: show all devices on the map. Zoom in and out. Tap one device and show its status card: speed, last update, battery or ignition if present.
5. **Device list**: open the device list and switch to another device.
6. **Trip replay**: Reports > Route (or Replay). Select the device and a date range with data, tap Show, play the route and drag the timeline.
7. **Events**: open the Events report or the alerts list and show a recent event (online, offline, geofence).
8. **Notification settings**: open the notification settings and show the alert types.
9. **Push notification**: with the app in the background, trigger an event for the demo device and show the push arriving on the lock screen, then tap it and show the app opening the event. Skip this step if you cannot trigger one.
10. **Relaunch with Face ID**: close the app from the app switcher and reopen it. Show Face ID unlocking the saved session.
11. **Logout**: Account menu > Logout, ending on the login page.

Apple also asks for registration, account deletion, user-generated content and paid content flows only when the app has them. This app has none of them, and the notes say so.

## 3. Before you submit

- [ ] Attach the recording in the Attachment field (.mov or .mp4). Replace the demo email and password. Test that login works on the TestFlight build and the demo account has devices with trip history, so the map and replay are not empty.
- [ ] Check the menu names in steps 3 to 5 of the notes against what the web UI shows, and fix any that differ.
- [ ] Check what the camera and QR code are used for in your flow and reword the Camera line if needed.
- [ ] If the server lets a user delete their own account or sign up, add it to the notes and the recording, because then Apple requires account deletion. If it does not, keep the "no in-app account creation" sentence.
- [ ] Screenshots must show the real map or replay, not the login page (guideline 2.3.3).
