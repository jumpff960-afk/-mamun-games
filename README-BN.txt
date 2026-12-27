MAMUN GAMES — NETLIFY ADMIN LOGIN SETUP
========================================

এই প্যাকেজে Netlify Functions + Netlify Blobs দিয়ে সার্ভার-সাইড অ্যাডমিন লগইন যোগ করা হয়েছে।
এটি শুধুমাত্র static HTML-এর password gate নয়। Password hash Netlify environment variable-এ থাকবে;
সেশন HttpOnly + Secure + SameSite=Strict cookie-তে থাকবে এবং server-side Netlify Blobs-এ যাচাই হবে।
ভুল লগইনে IP-ভিত্তিক ১৫ মিনিটে ৫টি চেষ্টার সীমা আছে। সেশন ৮ ঘণ্টা পরে শেষ হয়।

গুরুত্বপূর্ণ সীমাবদ্ধতা:
এই প্রথম সংস্করণে লগইন/লগআউট এবং dashboard access gate সুরক্ষিত। মূল সাইটের game list/upload
এখনও browser localStorage/IndexedDB-তে থাকে; সেগুলো সব visitor-এর মধ্যে sync হয় না। Production-এ
সেগুলোর জন্য আলাদা authenticated server API এবং storage rules যোগ করতে হবে।

সেটআপ:
1) এই ZIP extract করুন। public/index.html ফাইলটি ইতিমধ্যে তৈরি আছে; আপনার custom homepage থাকলে public/index.html-এ রাখুন।
2) netlify.toml, package.json এবং netlify/ folder root-এ রাখুন।
3) Netlify-তে এই folder deploy করুন (Git repository connect করাই ভালো)।
4) Netlify dashboard > Site configuration > Environment variables-এ যোগ করুন:
   ADMIN_USERNAME = আপনার পছন্দের admin username
   ADMIN_PASSWORD_HASH = generate-password-hash.mjs থেকে পাওয়া salt$hash value
5) Hash তৈরি করতে নিজের কম্পিউটারে Node.js ইনস্টল করে এই folder-এ চালান:
   node generate-password-hash.mjs
   অন্তত ১৪ অক্ষরের দীর্ঘ, অনন্য passphrase ব্যবহার করুন। Password manager-এ রাখুন।
6) Netlify environment variables save করে site redeploy করুন।
7) Site খুলে Admin চাপুন; username/password দিয়ে প্রবেশ করুন।

নিরাপত্তা:
- Plain password কখনো HTML, Git repository, বা public file-এ রাখবেন না।
- ADMIN_PASSWORD_HASH এবং ADMIN_USERNAME কেবল Netlify environment variables-এ রাখবেন।
- Netlify Blobs site-এর জন্য enabled/available থাকতে হবে।
- HTTPS (Netlify default) ব্যবহার করুন; Secure cookie HTTP localhost-এ কাজ নাও করতে পারে।
- Password ভুলে গেলে নতুন hash তৈরি করে ADMIN_PASSWORD_HASH update করে redeploy করুন।
- কোনো ব্যবস্থা ১০০% hack-proof নয়; account MFA এবং Netlify account security-ও চালু রাখুন।
