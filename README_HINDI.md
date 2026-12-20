# Desi AI — Flutter Android App

यह Desi AI ऐप का प्रोजेक्ट है। Android APK बनाने के लिए GitHub Actions workflow दिया गया है।

## जरूरी बातें
- पूरा Flutter source code repository में होना चाहिए; केवल README और workflow से APK नहीं बनेगा।
- `pubspec.yaml`, `lib/` और ऐप की बाकी source files को repository के root में रखें।
- GitHub Actions में `Build Android APK` workflow चलाएँ।
- सफल build के बाद `DESI-APK` नाम के artifact से `app-release.apk` डाउनलोड करें।
- Appwrite endpoint, project ID और function ID को ऐप की configuration के अनुसार सेट करें। API secrets को source code या GitHub repository में कभी न डालें।

## Local checks
```bash
flutter pub get
flutter analyze
flutter test
flutter build apk --release
```

## GitHub Actions
Repository के `Actions` टैब में `Build Android APK` चुनकर `Run workflow` दबाएँ।
