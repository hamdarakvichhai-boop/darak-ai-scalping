# DARAK AI SCALPING — Android PWA V1.0

## Khmer / ខ្មែរ

នេះជាកម្មវិធី Web App ប្រភេទ PWA ដែលអាចដំឡើងលើ Android Home Screen តាម Google Chrome បាន។ វាជាផ្ទាំងបង្ហាញ និងគ្រប់គ្រង UI ប៉ុណ្ណោះនៅជំហាននេះ។

**ចំណុចសំខាន់៖** វាមិនទាន់ភ្ជាប់ MT5 ឬបើកបិទការជួញដូរពិតទេ។ ប៊ូតុង START/STOP ត្រូវបានបិទដោយចេតនា រហូតដល់មាន MT5 Bridge ដែលមានសុវត្ថិភាព។ កុំដាក់ MT5 password ក្នុង App។

### របៀបដំឡើងលើ Android
1. ដាក់ឯកសារទាំងអស់ក្នុង ZIP នេះលើ HTTPS hosting (ឧ. hosting ដែលអ្នកគ្រប់គ្រង)។
2. បើក URL របស់ App តាម Google Chrome លើ Android។
3. ចុច Chrome menu (⋮) → **Install app** ឬ **Add to Home screen**។
4. បើក DARAK AI ពី Home Screen។

PWA ត្រូវការបើកតាម HTTPS ឬ localhost ដើម្បីដំឡើង និងប្រើ offline cache។

## English

This is an installable Progressive Web App (PWA) dashboard for Android. It is currently a front-end prototype only.

**Important:** It is NOT connected to MT5 and cannot execute trades yet. START/STOP controls are intentionally disabled until a secure, authenticated MT5 bridge is implemented. Never enter your MT5 trading password into this app.

### Android installation
1. Deploy all files in this ZIP to HTTPS hosting you control.
2. Open the hosted URL in Google Chrome on Android.
3. Open Chrome menu (⋮) → **Install app** or **Add to Home screen**.
4. Launch DARAK AI from the home screen.

PWA installation and offline caching require HTTPS (or localhost).

## Next integration required
- MT5 EA running on Windows VPS/PC.
- Authenticated HTTPS bridge/API between the Android app and MT5.
- Server-side authentication, access tokens, request signing, and audit logs.
- Live account data endpoints and explicit START/STOP command endpoints.
- EA-side risk limits that cannot be overridden by the phone UI.

Do not expose an MT5 terminal to the public internet. Do not store broker passwords or API secrets in browser local storage.
