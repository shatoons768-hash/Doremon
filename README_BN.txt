DOREMON Android Starter (v0.1.0)

এটি Doremon-এর প্রথম Android প্রোটোটাইপ সোর্স কোড।

বর্তমান প্রোটোটাইপে:
- বাংলা/English/हिन्दी ভাষা নির্বাচন
- Android Speech Recognition দিয়ে ভয়েস ইনপুট
- ফোনের Text-to-Speech দিয়ে উত্তর
- YouTube, Facebook, WhatsApp ও Camera খোলা
- সাধারণ সময়ের অ্যালার্ম/রিমাইন্ডার নোটিফিকেশন

গুরুত্বপূর্ণ সীমাবদ্ধতা:
- অফলাইন ভয়েস কাজ করবে কি না তা ফোনের Speech Services এবং ভাষার অফলাইন প্যাকের ওপর নির্ভর করে।
- কিছু ফোনে বাংলা/হিন্দি অফলাইন ভয়েস প্যাক নাও থাকতে পারে।
- এখনো পূর্ণ AI কথোপকথন, স্বয়ংক্রিয় দৈনিক রুটিন, স্থায়ী মেমোরি, সব অ্যাপের জন্য কমান্ড, বা wake-word ("Hey Doremon") নেই।
- Android-এর অনুমতি ও ব্যাটারি অপ্টিমাইজেশনের কারণে কিছু ব্যাকগ্রাউন্ড কাজের জন্য সেটিংস পরিবর্তন লাগতে পারে।
- অনলাইন AI যোগ করতে নিরাপদ সার্ভার/API ব্যবস্থা লাগবে; API key সরাসরি APK-তে রাখা নিরাপদ নয়।

APK বানানোর নিয়ম:
1. কম্পিউটারে Android Studio ইনস্টল করুন।
2. Android Studio-তে এই ফোল্ডারটি Open করুন।
3. Gradle Sync শেষ হওয়া পর্যন্ত অপেক্ষা করুন।
4. Build > Build Bundle(s) / APK(s) > Build APK(s) নির্বাচন করুন।
5. Build সফল হলে app/build/outputs/apk/debug/app-debug.apk পাওয়া যাবে।

ফোনে পরীক্ষা:
- APK ইনস্টল করে Microphone permission দিন।
- অ্যালার্ম নোটিফিকেশনের permission চাইলে দিন।
- Android 12+ এ exact alarm permission চাইলে অনুমতি দিন।
- প্রথমে "YouTube খোলো" বা "সকাল ৭টায় অ্যালার্ম দাও" দিয়ে পরীক্ষা করুন।

প্রয়োজন: Android Studio, Android SDK 35, JDK 17.
