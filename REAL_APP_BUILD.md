# Bharat Reuse — Real Android App Build

This project is mobile-ready and includes a Capacitor Android project under `android/`.

## Included
- Marketplace listings
- Accounts and login
- Seller listings and image upload
- Buyer orders
- Seller/admin dashboards
- Commission accounting
- Addresses and shipment tracking model
- Android wrapper project
- Installable PWA shell

## Real-money requirement
Cashfree production credentials and a deployed HTTPS backend are required for live UPI payments. Cashfree secrets must remain server-side and never be placed in `public/app.js` or the Android app.

## Build
```bash
npm install
npx cap sync
cd android
./gradlew assembleDebug
```

APK output: `android/app/build/outputs/apk/debug/app-debug.apk`
