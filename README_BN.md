# ExamMaster BD — অনলাইন প্রকাশের জন্য প্রস্তুত প্রজেক্ট

## শিক্ষার্থীদের অভিজ্ঞতা
শিক্ষার্থী অ্যাকাউন্ট/পাসওয়ার্ড ছাড়াই শুধু নাম লিখে SSC বা HSC নির্বাচন করে পরীক্ষা দিতে পারবে।

## Admin সুবিধা
- Admin password সার্ভারের `ADMIN_PASSWORD` environment variable-এ রাখা হয়; সোর্স কোডে নয়।
- পরীক্ষা, MCQ, চারটি অপশন, সঠিক উত্তর, ব্যাখ্যা, সময়, নম্বর ও নেগেটিভ মার্কিং নির্ধারণ।
- শিক্ষার্থীদের ফলাফল দেখা।
- Admin session ৮ ঘণ্টা কার্যকর থাকে এবং login-এ rate limit আছে।

## স্থানীয়ভাবে চালানো
Node.js 20+ লাগবে।
1. ZIP extract করুন।
2. টার্মিনালে প্রজেক্ট ফোল্ডারে `npm install` চালান।
3. কমপক্ষে ১২ অক্ষরের অনন্য Admin password environment variable-এ সেট করুন।
   - macOS/Linux: `export ADMIN_PASSWORD='আপনার-নিজস্ব-শক্তিশালী-পাসওয়ার্ড'`
   - Windows PowerShell: `$env:ADMIN_PASSWORD='আপনার-নিজস্ব-শক্তিশালী-পাসওয়ার্ড'`
4. `npm start`
5. `http://localhost:3000` খুলুন।

## অনলাইনে প্রকাশ করতে যা লাগবে
এই প্রজেক্ট Node.js host বা Docker host-এ deploy করা যাবে।
- Build: `npm install`
- Start: `npm start`
- Node: 20 বা নতুন
- Secret environment variable: `ADMIN_PASSWORD` (কমপক্ষে ১২ অক্ষর, অনন্য)
- Persistent storage/volume mount: `/var/data`
- Database path: `/var/data/exammaster.db`
- HTTPS অবশ্যই চালু রাখুন।

**গুরুত্বপূর্ণ:** SQLite database টিকিয়ে রাখতে hosting provider-এ persistent disk/volume লাগবে। শুধু ephemeral/free filesystem হলে restart বা redeploy-এ ফলাফল হারাতে পারে। Hosting plan ও domain কেনা/সংযুক্ত করা এই ZIP থেকে স্বয়ংক্রিয়ভাবে করা যায় না।

## এই সংস্করণে নিরাপত্তা উন্নয়ন
- উত্তর সার্ভারেই যাচাই হয়; ব্রাউজারে সঠিক উত্তর পাঠানো হয় না।
- পরীক্ষার সময় সার্ভারে রেকর্ড হয় এবং নির্ধারিত সময় + ১৫ সেকেন্ডের পর submit প্রত্যাখ্যান হয়।
- Attempt token একবারই ব্যবহার করা যায়।
- Admin password কোড বা ZIP-এ রাখা হয়নি।
- SQLite foreign key এবং WAL mode চালু।
