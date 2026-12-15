# Islamic Life — New Version

**প্রতিষ্ঠাতা ও নির্মাতা:** ইস্রাফিল তানিম  
**স্লোগান:** ইসলামি জ্ঞান, শিক্ষা ও সুন্দর জীবনচর্চার ডিজিটাল সঙ্গী।  
**প্ল্যাটফর্ম:** Web App, PWA এবং Capacitor Android project

## এই সংস্করণে বাস্তবায়িত
- বিদ্যমান Welcome/Splash Page অপরিবর্তিত রাখা হয়েছে।
- সাদা ও আকাশি নীলভিত্তিক নতুন UI theme।
- নিচে নির্ধারিত পাঁচটি নেভিগেশন: হোম, কুরআন, মাদ্রাসা, বুকমার্ক, সেটিংস।
- বিদ্যমান কুরআন, হাদিস, দোয়া, নামাজ, কিবলা, তাসবিহসহ কার্যকর অংশ সংরক্ষণ।
- মাদ্রাসা ব্যবস্থাপনা ও ডিরেক্টরি UI বিদ্যমান কোড থেকে রাখা হয়েছে।
- বুকমার্কের জন্য LocalStorage-ভিত্তিক সংরক্ষণ কাঠামো।
- সেটিংসে ভাষা-টগল, ফন্ট সাইজ, থিম, অবস্থান ও গোপনীয়তা-সংক্রান্ত তথ্য।
- PWA manifest-এর রং আপডেট।

## গুরুত্বপূর্ণ সীমাবদ্ধতা — প্রকাশের আগে সম্পন্ন করতে হবে
1. **১৫ লাইনের হিফজ কুরআন:** AmalKit রেফারেন্স ও ৬১০ পৃষ্ঠার নির্দিষ্ট ইমদাদিয়া সংস্করণের লাইসেন্সপ্রাপ্ত পৃষ্ঠা-ডেটা/স্ক্যান মূল ZIP-এ ছিল না। তাই ভুয়া পৃষ্ঠা বা আরবি পাঠ তৈরি করা হয়নি। UI-তে পৃষ্ঠা নির্বাচন রাখা হয়েছে; আসল পৃষ্ঠা-ডেটা যুক্ত ও যাচাই না করা পর্যন্ত এটি সম্পূর্ণ ১৫-লাইন মুশাফ রিডার নয়।
2. **Firebase:** Firebase project config, Authentication, Firestore, Storage ও Security Rules এই ZIP-এ সংযুক্ত নয়। মাদ্রাসার তথ্য বর্তমানে লোকাল ডিভাইসে থাকে; অনলাইন বহু-ব্যবহারকারী সুবিধা বা প্রকৃত গোপনীয়তা চালু হয়েছে বলে গণ্য করা যাবে না।
3. **মাদ্রাসা ডিরেক্টরি:** যাচাইকৃত জাতীয় ডেটাসেট সরবরাহ করা হয়নি। খালি ডিরেক্টরি ও আবেদন UI রাখা হয়েছে; কোনো প্রতিষ্ঠানকে যাচাই ছাড়া তালিকাভুক্ত করা হয়নি।
4. **APK:** এই ZIP হলো ওয়েব/PWA সোর্স ও Capacitor কনফিগারেশন। Android APK তৈরি করতে Android Studio/SDK, Capacitor Android platform এবং build environment লাগবে।

## চালানো
- `index.html` লোকাল সার্ভার বা GitHub Pages-এ প্রকাশ করুন।
- PWA-এর জন্য HTTPS প্রয়োজন।
- Capacitor build-এর জন্য `npm install` চালিয়ে Android platform সংযুক্ত/সিঙ্ক করে Android Studio-তে build করুন।

## মূল ফাইল
- `index.html` — অ্যাপ
- `developer.html` — নির্মাতার পরিচয়
- `manifest.json` — PWA manifest
- `sw.js` — Service Worker
- `capacitor.config.json` — Capacitor configuration

**Copyright © Islamic Life — All Rights Reserved**


### Prayer schedule & brand assets update
- Prayer times are calculated locally from the saved latitude/longitude and timezone.
- Calculation presets and Hanafi/standard Asr settings are selectable; manual minute adjustment is available.
- `logo.svg` is the editable vector master. PNG launcher icons are exported from this SVG for Android/PWA compatibility.
- Prayer times are estimates; verify with the local mosque timetable.


## Settings update (v3.0.1)

The Settings screen includes a 10-language selector (Bangla, English, Urdu, Hindi, Arabic, Persian, Turkish, Indonesian, Malay, French), light/dark/system theme selection, accent color, font and text-size controls, local notification preferences, region/date preferences, animation preference, privacy/help links, and app information. Settings are stored locally on the device. The language selector and navigation labels are translated; not all Quranic or educational content is translated into every language. Notification preferences are stored locally and do not by themselves enable server push notifications.


## Uploaded HTML design added
- `provided-home-design.html` — the HTML supplied with this update, included as a standalone design preview.
- `theme-preview-v2.html` — the existing theme preview retained.
- The supplied HTML is a visual preview: its sample quick-entry tiles and buttons show toast messages and are not wired to the app's full feature modules.
- The production `index.html`, existing navigation, madrasa section, Quran content, settings, and other app functions were preserved rather than replacing them with a preview page.
- The Service Worker shell cache was versioned to `v4.1.1` and now includes the new preview page.
