# NOVA — Native Android starter

এটি আপনার দেওয়া `ForexNewsBD_Premium_Animation_Trial.zip`-এর নাম, আইকন ও মূল NOVA ধারণা ধরে তৈরি একটি **নেটিভ Android (Kotlin + Jetpack Compose) starter project**। এটি WebView wrapper নয়।

## এই প্রজেক্টে এখন যা আছে
- Native Android navigation: Home, Shorts, Live, Search, Profile
- Animated screen transition ও premium dark/purple UI
- Sample Forex learning/news feed
- Local sample ranking logic
- Feed item detail ও Like interaction
- Shorts-এর sample vertical card feed
- Live learning-room preview ও sample session list
- Local editable profile demo
- Search filter ও bottom navigation
- আপনার মূল ZIP-এর app icon ব্যবহার

## যা এখনো production-ready নয়
- Real Forex news/data API বা live prices
- User accounts, real Gmail/SMS OTP, CAPTCHA
- Server-side video upload, hosting, playback, comments/chat
- Persistent watch history ও recommendation personalization
- Real-time push notifications
- Release signing, device QA ও Play Store compliance

ডেমো কনটেন্টকে লাইভ সংবাদ বা আর্থিক পরামর্শ হিসেবে ব্যবহার করবেন না।

## APK build করার নিয়ম
1. Android Studio (stable) ইনস্টল করুন।
2. এই project folder-টি Android Studio-তে Open করুন।
3. Android SDK Platform 35 এবং JDK 17 ইনস্টল/সিলেক্ট করুন।
4. Gradle Sync সম্পন্ন করুন।
5. Build > Build Bundle(s) / APK(s) > Build APK(s) নির্বাচন করুন।
6. Debug APK পাবেন: `app/build/outputs/apk/debug/app-debug.apk`

Release APK-এর জন্য আপনার নিজের release keystore দিয়ে signing configure করতে হবে।

**এই পরিবেশে Android SDK/Gradle build tool নেই; তাই এই ZIP-টি source project, compiled APK নয়।**


## ব্র্যান্ড আপডেট
- App display name: NOVA
- Tagline: TRADE • NEWS • CONNECT
- Theme: Dark / Neon Purple

## গুরুত্বপূর্ণ
এটি Native Android source project। এই প্যাকেজে প্রস্তুত APK নেই। Android Studio ও Android SDK দিয়ে Build করে APK তৈরি করতে হবে। Live news, real authentication, video streaming ও server-based recommendations এখনো backend/API সংযোগ ছাড়া কাজ করবে না।

## এই আপডেটে
- অ্যাপের দৃশ্যমান ব্র্যান্ডিং NOVA
- Live, Shorts ও Profile-এর placeholder-গুলোকে interactive demo screen দিয়ে প্রতিস্থাপন
- Project root name NOVA

## এখনো বাইরের সার্ভিস ছাড়া সম্ভব নয়
- আসল Forex news/live rates: নির্ভরযোগ্য data provider/API এবং backend দরকার
- Gmail/SMS OTP ও CAPTCHA: authentication provider এবং server-side verification দরকার
- Video upload/streaming/comments/chat: media storage, streaming service ও backend দরকার
- ব্যবহারকারীদের watch history-ভিত্তিক recommendation: consent, backend database ও ranking service দরকার
- Push notification: Firebase/অন্য push provider কনফিগারেশন দরকার

কোনো API key, password বা private credential APK-তে hard-code করবেন না। এই সংস্করণের Live/Shorts data sample; এগুলোকে real-time service হিসেবে দেখানো হচ্ছে না।


## Version 1.1.0 update
- Profile tab এখন local editable profile screen দেখায়।
- Notification icon-এ tap করলে notification inbox-এর demo dialog দেখায়।
- Tab, search ও liked-state configuration change-এর পর restore করার জন্য saveable state ব্যবহার করে।
- Version code/name আপডেট করা হয়েছে।

**সীমাবদ্ধতা:** এগুলো local demo interaction; account sync, server storage, real push notifications, live news/video এখনো backend/provider ছাড়া চালু নয়।
