# জলহস্তীর তরমুজ ভোজ — APK বানানোর নিয়ম

এই প্রজেক্ট GitHub-এ আপলোড করলে GitHub নিজেই ফ্রিতে APK বানিয়ে দেবে। কম্পিউটারে Android Studio লাগবে না।

1. github.com-এ অ্যাকাউন্ট খোলো, তারপর New repository দিয়ে `HippoGame` নামে একটা repository বানাও।
2. Zip ফাইলটা Extract করো। ভেতরের সব ফাইল ও ফোল্ডার (লুকানো `.github` ফোল্ডারসহ) repository পেজে "uploading an existing file" লিংকে ড্র্যাগ করে আপলোড দাও, তারপর Commit changes চাপো।
3. Actions ট্যাবে "Build APK" চলবে (৩-৬ মিনিট)। সবুজ টিক এলে ওই রান খুলে নিচের Artifacts থেকে `HippoGame-APK` ডাউনলোড করো।
4. ডাউনলোড হওয়া zip Extract করলে `app-debug.apk` পাবে। ফোনে এনে ট্যাপ করো, "Install unknown apps" এর অনুমতি দিয়ে Install করো।

গেমটা বদলাতে চাইলে শুধু `app/src/main/assets/index.html` ফাইলটা এডিট করো।
