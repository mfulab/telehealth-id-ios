# Telemedicine Patient Identity Verification sample for iOS Swift

Confirm a patient is the person they claim to be before a virtual consultation starts.

Telemedicine Patient Identity Verification is a common need for teams building with iOS (Swift). This project gives you a working base that uses the FaceOnLive SDK.

## Project layout

```
telehealth-id-ios/
├── README.md
├── .gitignore
├── App/ContentView.swift
├── App/CaptureModel.swift
└── App/Info.plist
```

## Requirements

- Xcode, current stable release
- An iPhone with a front camera
- The FaceOnLive iOS framework from its release page

## Highlights

- Patient identity check before video visits
- Matching against the ID document or insurance card
- Protecting patient records from impersonation
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-iOS), written in Swift
- Includes starter Swift source files for the app

## Security notes

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## Quick start

1. Download the SDK files from [Face-Recognition-SDK-iOS releases](https://github.com/FaceOnLive/Face-Recognition-SDK-iOS/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [Face-Recognition-SDK-iOS](https://github.com/FaceOnLive/Face-Recognition-SDK-iOS).
4. Open the project in Xcode and run it on a test device.

Tip: Add a camera usage description to `Info.plist`, or the system will block the capture.

## About this use case

Before a consultation the clinician needs confidence that the patient is who they say they are. Keep patient images out of logs and limit who can read the result.

## Related FaceOnLive SDKs

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

## Contributing

Corrections and small fixes are welcome. For SDK licensing questions, use the contact details in the organization profile.
