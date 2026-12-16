# BANGLA FIRE - ঠিক করা প্যাকেজ

## কী ঠিক হয়েছে
1. লোডিংয়ে আটকে থাকার আসল কারণ: কোডে `RAR` ভেরিয়েবল সংজ্ঞার আগে ব্যবহার হচ্ছিল (JS error), তাই গেম শুরুই হতো না। ঠিক করা হয়েছে।
2. ম্যাচের ভেতরে `now is not defined` error ঠিক করা হয়েছে।
3. three.js আগে ইন্টারনেট (CDN) থেকে আসত। APK বা অফলাইনে সেটা আটকে যায়। এখন `three.min.js` ফাইলটা সাথেই আছে।
4. sw.js এখন সব ফাইল ক্যাশ করে, অফলাইনে চলে।
5. manifest.json এ আইকনের purpose আলাদা করা হয়েছে (any / maskable)।
6. নকল Google / Facebook / VK / Email-পাসওয়ার্ড লগইন লুকানো হয়েছে। ওগুলো আসল লগইন নয় (কোনো সার্ভার নেই), অথচ খেলোয়াড়কে আসল লগইন মনে করিয়ে পাসওয়ার্ড চায়। এখন শুধু "Continue as Guest" আছে।

## GitHub Pages এ তোলা
index.html, three.min.js, manifest.json, sw.js, icon-192.png, icon-512.png - সবগুলো রিপোজিটরির root এ তুলুন (শুধু index.html ও manifest.json নয়)। Settings > Pages থেকে চালু করুন, তারপর লিংক PWABuilder এ দিন।
