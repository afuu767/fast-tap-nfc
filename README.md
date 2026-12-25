# Fast Tap NFC

## Run it
1. Install Flutter (current stable, 3.35 or newer) and Android Studio. Run `flutter doctor`.
2. `flutter create fast_tap_nfc`
3. Copy this project's `lib/` and `pubspec.yaml` over the new project's. Delete `test/widget_test.dart`.
4. `cd fast_tap_nfc && flutter pub get`
5. Add the Android or iOS setup below.
6. Plug in a phone (Android: enable Developer options and USB debugging), then `flutter run`.

No NFC or using an emulator? Open Settings in the app and turn on **Demo mode**.

## Android
Edit `android/app/src/main/AndroidManifest.xml` using `platform/AndroidManifest_additions.xml`.

## iOS
Needs a Mac, Xcode, a real iPhone (7 or newer) and a paid Apple Developer account for NFC.
1. Add to `ios/Runner/Info.plist`:

       <key>NFCReaderUsageDescription</key>
       <string>Read and write NFC tags.</string>

2. Open `ios/Runner.xcworkspace`. Runner target > Signing & Capabilities: pick your team,
   then + Capability > Near Field Communication Tag Reading.
3. Check `Runner.entitlements` contains:

       <key>com.apple.developer.nfc.readersession.formats</key>
       <array><string>TAG</string></array>

## Limits
- Blank tags must already be NDEF-formatted.
- Wi-Fi is saved as a `WIFI:` text record. Phones will not auto-join by tapping it, and the
  password is readable by anyone who scans the tag or opens your history.
- "Sound on scan" uses the system click, which follows the phone's touch-sound setting.
- iOS has no NFC on/off switch, so there is no settings button there.
