# Rakta-Seva Connect

Rakta-Seva Connect is a Kotlin Android demo app for emergency blood donor alerts at taluka level.

## Features

- Donor registry model with blood group, location, phone, and last donation date.
- Emergency request screen for a mocked hospital.
- 10 km proximity filtering using the Haversine distance formula.
- Automatic 90-day cooldown hiding for recent donors.
- Donor privacy flow: phone number appears only after the donor accepts.
- Local high-priority notification simulation.
- Firebase Cloud Messaging service class ready for real backend alerts.

## Run in Android Studio

1. Open this folder in Android Studio.
2. Let Gradle sync download dependencies.
3. Run the `app` configuration on an emulator or Android phone.
4. Grant notification permission on Android 13+.

## FCM Setup

The app includes `RaktaFirebaseMessagingService`.
The Android app now reads a real FCM token and subscribes the signed-in donor to a blood-group topic such as `blood_o_positive`.

To enable real FCM alerts:

1. Create a Firebase project.
2. Add an Android app with package name `com.raktaseva.connect`.
3. Download `google-services.json` into `app/`.
4. Sync Gradle again in Android Studio.
5. Run the app and open Profile to see the FCM registration token.
6. Send data messages with keys like `bloodGroup`, `hospitalName`, and `note`.

This project also includes a sample Firebase Cloud Functions backend in `firebase-backend/functions`.
After installing Firebase CLI, deploy it from the `firebase-backend` folder, then call the HTTPS function with JSON:

```json
{
  "bloodGroup": "O+",
  "hospitalName": "Krishna Hospital, Karad",
  "note": "Replacement donor needed immediately."
}
```

The function sends a high-priority FCM data message to the matching blood-group topic.

The app is intentionally still runnable before Firebase configuration. Once `app/google-services.json` exists, the Google Services plugin is applied automatically.

## Real Location

The app now uses Google Play services location APIs.

- Sign in or open Profile.
- Tap `Use current GPS location`.
- Allow location permission.
- The emergency request and signed-in donor profile use the live latitude/longitude for 10 km filtering.
