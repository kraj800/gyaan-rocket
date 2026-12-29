# Gyaan Rocket: Google Play release checklist

## 1. Install Android Studio
Install Android Studio and Android SDK Platform 35 or newer. Open the Android project and accept Gradle/SDK prompts.

## 2. Prepare store identity
Create or confirm a Google Play Developer account. The package ID is `com.gyaanrocket.app`; changing it after release requires a new app listing.

## 3. Add signing
In Android Studio, use **Build > Generate Signed Bundle / APK**.
- Key store: a secure `.jks` or `.keystore` file kept outside the source project
- Save the key passwords safely
- Upload only the signed **AAB**
- Back up the key store; Google Play App Signing is strongly recommended

## 4. Build from terminal
```bash
npm install
npx cap add android
npm run android:bundle
```

The output is `android/app/build/outputs/bundle/release/app-release.aab`.

## 5. Store listing
Required items:
- App name: Gyaan Rocket
- Short description: Fast Hinglish quiz for Classes 1-10
- Full description: maths, science, English and GK practice with offline play, scores and XP
- App icon: 512 x 512 PNG
- Feature graphic: 1024 x 500 PNG
- Screenshots: at least 2, 1080 x 1920 PNG/JPEG recommended
- Privacy policy URL: host `privacy-policy.html` on a public HTTPS URL
- Developer email and address

## 6. Submit
Complete Data Safety, Content Rating, Target Audience, Ads declaration, App Content and Store Listing sections, then upload the AAB to Internal Testing and test the install.
