# Hotel and Rental Guest Check-In on Linux Python ID OCR

Verify guests against their ID document at hotel, hostel and short-term rental check-in.

Hotel and Rental Guest Check-In is a common need for teams building with Linux (Python ID OCR). This project gives you a working base that uses the FaceOnLive SDK.

## Project layout

```
face-hotel-check-in-linux-id-ocr/
├── README.md
├── .gitignore
├── app.py
├── requirements.txt
├── frontend/index.html
├── frontend/styles.css
└── frontend/app.js
```

## Requirements

- Python 3
- Linux
- The FaceOnLive ID Card and Passport package

## Highlights

- Guest ID document scanning and MRZ reading
- Selfie match against the document photo
- Digital check-in without front-desk queues
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Linux), written in Python
- Includes a browser capture page in `frontend/` and a backend in Python

## Security notes

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## Quick start

1. Download the SDK files from [ID-Card-Passport-Recognition-SDK-Linux releases](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Linux/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [ID-Card-Passport-Recognition-SDK-Linux](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Linux).
4. Start the on-premise SDK service on port 8082, activate it with your license, then start this backend and open `frontend/index.html` in a browser.

Tip: Test with sample documents you have permission to use, never real customer IDs.

## About this use case

Guest check-in combines document reading with a selfie match. Show the scanned document details before the match so a misread is caught before the guest reaches the desk.

## Related FaceOnLive SDKs

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

Personal test project for the FaceOnLive SDK. The SDK itself is documented in [ID-Card-Passport-Recognition-SDK-Linux](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Linux).
