Last Zone 3D — অ্যান্ড্রয়েড অ্যাপ প্রজেক্ট
=============================================

এই ফোল্ডারটা একটা পূর্ণ অ্যান্ড্রয়েড প্রজেক্ট। ভেতরে গেমটা (app/src/main/assets/index.html)
একটা পূর্ণ-স্ক্রিন WebView-তে চলে। APK বানানোর দুটো উপায় আছে।

লাগবে: অ্যান্ড্রয়েড ৭ বা তার পরের ফোন, আর আপডেট করা "Android System WebView" / Chrome।

--------------------------------------------------------------
উপায় ১ (সবচেয়ে সহজ, কিছু ইনস্টল করতে হবে না): GitHub দিয়ে
--------------------------------------------------------------
১. github.com-এ বিনামূল্যে অ্যাকাউন্ট খোলো (থাকলে লগইন করো)।
২. New repository চাপো। নাম দাও lastzone3d, Private রাখলেও চলবে। Create করো।
৩. "uploading an existing file" লিংকে ক্লিক করো। এই জিপ unzip করে ভেতরের সব ফাইল ও ফোল্ডার
   (app, gradle, build.gradle, settings.gradle, gradle.properties, gradlew, gradlew.bat ...)
   টেনে এনে ছাড়ো। Commit changes চাপো।
৪. এবার workflow ফাইলটা যোগ করতে হবে (লুকানো ফোল্ডার তাই আলাদা করে):
   Add file → Create new file → নামের ঘরে লেখো:  .github/workflows/build-apk.yml
   ফাইলের ভেতরে  github-workflow/build-apk.yml  এর পুরো লেখা কপি করে বসাও → Commit।
৫. উপরের Actions ট্যাবে যাও → "Build Android APK" → Run workflow।
৬. ৫-১০ মিনিট পর কাজ সবুজ হলে ওই রানে ক্লিক করো → নিচে Artifacts থেকে LastZone3D-apk নামাও।
৭. জিপ খুলে app-debug.apk ফোনে পাঠাও, খুলে ইনস্টল করো
   (প্রথমবার "অজানা উৎস থেকে ইনস্টল" চালু করতে বলবে)।
   এই ধাপে three.js নিজে থেকে ডাউনলোড হয়ে অ্যাপের ভেতরে ঢুকে যায়, তাই অ্যাপ ইন্টারনেট ছাড়াও চলবে।

--------------------------------------------------------------
উপায় ২: নিজের কম্পিউটারে Android Studio দিয়ে
--------------------------------------------------------------
১. developer.android.com/studio থেকে Android Studio ইনস্টল করো।
২. (ঐচ্ছিক, অফলাইনে চালাতে চাইলে)
   https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js  ফাইলটা নামিয়ে
   app/src/main/assets/ ফোল্ডারে three.min.js নামে রাখো।
   না রাখলে অ্যাপ চালু হওয়ার সময় ইন্টারনেট থেকে এটা নেবে।
৩. Android Studio-তে Open → এই ফোল্ডারটা বেছে নাও। Gradle sync শেষ হতে দাও (ইন্টারনেট লাগবে)।
৪. মেনু: Build → Build Bundle(s) / APK(s) → Build APK(s)।
   তৈরি APK: app/build/outputs/apk/debug/app-debug.apk
   অথবা ফোন USB দিয়ে লাগিয়ে সরাসরি Run (সবুজ তীর) চাপো।

--------------------------------------------------------------
পরে নাম ঠিক হলে
--------------------------------------------------------------
- অ্যাপের নাম: app/src/main/res/values/strings.xml  এর app_name
- অ্যাপ আইডি (ঐচ্ছিক): app/build.gradle  এর applicationId ও namespace
  (বদলালে MainActivity.java-র package লাইন আর ফোল্ডারের নামও মেলাতে হবে।
   আমাকে নামটা দিলে আমিই সব বদলে নতুন জিপ বানিয়ে দেব।)
- আইকন: app/src/main/res/mipmap-* ফোল্ডারে (বড় ছবি: app/src/main/ic_launcher-playstore.png)

Play Store-এ দিতে চাইলে সাইন-করা release (AAB) লাগবে আর Google-এর এককালীন ডেভেলপার ফি লাগে।
নিজের বা বন্ধুদের ফোনে দেওয়ার জন্য উপরের APK-ই যথেষ্ট।

অ্যাপের ভেতরে: Back বোতাম চাপলে খেলা বিরতি (Pause) হয়, আবার চাপলে চালু হয়, মেনুতে চাপলে অ্যাপ বন্ধ হয়।
ফোন সবসময় আড়াআড়ি (landscape) ভাবে চলে।
