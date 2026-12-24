# Fourteen Association — প্রাথমিক PWA

## ফোনে চালানোর প্রস্তুতি
1. ZIP ফাইলটি Extract করুন।
2. `index.html` ফাইলটি ব্রাউজারে খুলে প্রাথমিকভাবে পরীক্ষা করা যায়।
3. অনলাইনে ইনস্টলযোগ্য PWA করতে HTTPS hosting (যেমন GitHub Pages) প্রয়োজন। `manifest.webmanifest` ও `sw.js` একই ফোল্ডারে রাখতে হবে।
4. হোস্ট করার পর Android Chrome-এ সাইট খুলে `Install app` বা `Add to Home screen` নির্বাচন করুন।

## এই প্রোটোটাইপে আছে
- ৩১ সদস্যের প্রাথমিক তালিকা (মাসিক মোট চাঁদা ৳৫১,০০০)
- ম্যানুয়াল জমা এন্ট্রি: সদস্য, পরিমাণ, তারিখ, মাধ্যম
- নতুন সদস্য যোগ
- মোট এন্ট্রি করা জমা
- মাসভিত্তিক জমার রিপোর্ট
- ব্যাকআপ ডাউনলোড ও পুনরুদ্ধার

## গুরুত্বপূর্ণ সীমাবদ্ধতা
- তথ্য আপাতত শুধু এই ফোন/ব্রাউজারের Local Storage-এ থাকে; অন্য ফোনে নিজে থেকে Sync হয় না।
- বকেয়া তালিকাটি এখন প্রাথমিক সরল হিসাব; জরিমানা, FIFO সমন্বয়, সদস্যভিত্তিক জরিমানা বিরতি এবং পূর্ণ লেজার পরবর্তী ধাপে যাচাই করে যুক্ত করতে হবে।
- বাস্তব হিসাব চালুর আগে কয়েকটি পরীক্ষামূলক মাসের ডেটা দিয়ে সব ফল যাচাই করুন।
- এটি এখনো APK নয়; PWA হিসেবে হোস্ট করে Chrome থেকে ইনস্টল করার জন্য প্রস্তুত করা সোর্স।


## ভাষা ও ফন্ট
- অ্যাপের ইন্টারফেস বাংলা ভাষায়।
- বাংলা লেখার জন্য Noto Sans Bengali ওয়েব ফন্ট যুক্ত করা হয়েছে।
- প্রথমবার ফন্ট লোড করতে ইন্টারনেট প্রয়োজন হতে পারে; ফন্ট না এলে ফোনের বাংলা সিস্টেম ফন্ট ব্যবহার হবে।
- সদস্যদের নাম মূল তালিকার বানান অনুযায়ী রাখা হয়েছে।


## নতুন সদস্য প্রোফাইল সুবিধা (পরীক্ষামূলক)
- সদস্যের পিতা-মাতা, ফোন, ঠিকানা, যোগদানের তারিখ ও নোট সংরক্ষণ।
- PDF/JPG/PNG নথি (প্রতি ফাইল সর্বোচ্চ ১.৫ MB) স্থানীয় ব্রাউজারে সংরক্ষণ।
- সদস্যের মাসিক শেয়ার মে ২০২৬ থেকে পূর্বপ্রযোজ্যভাবে পরিবর্তন।
- সদস্যভিত্তিক জরিমানা Pause/Resume অবস্থা ও ইতিহাস।
- ব্যাকআপ JSON-এ সদস্যের প্রোফাইল ও নথিও অন্তর্ভুক্ত।

সতর্কতা: এটি এখনও স্থানীয় পরীক্ষামূলক সংস্করণ। জরিমানা ও বকেয়ার পূর্ণ FIFO গণনা এই সংস্করণে বাস্তবায়িত নয়; প্রকৃত হিসাবের আগে যাচাই আবশ্যক। বড় নথি আপলোড করবে না এবং নিয়মিত ব্যাকআপ রাখবে।


## Online multi-user upgrade — development branch

Development branch: `feature/online-multiplayer-ui`

### First UI refresh
- Updated the mobile-first interface with a cleaner dashboard, refined spacing, cards, controls and responsive layouts.
- Added saved Light/Dark/System theme preferences.
- Added saved language preference (Bengali/English selector); full translation wiring is a follow-up task.
- Added adjustable text size and per-category notification preferences.
- Expanded Settings with security, association rules, audit and backup sections.

### Important implementation status
- This branch is a development preview; the published GitHub Pages app on `main` is unchanged.
- Authentication, central database, private file storage, server-side role permissions, cross-device sync and Treasurer push notifications are not connected yet.
- Do not use this development preview as the official financial ledger until the Supabase backend and migration tests are complete.
- No NID image upload should be added; NID is intended as a text field only.


## Supabase connection scaffold — development only

Branch: `feature/supabase-backend-connection`

Files added:
- `supabase-config.js`: project URL is prefilled; add the project's **Publishable Key** to `publishableKey`.
- `supabase-client.js`: browser client helpers for email/password authentication and reading the signed-in user's own profile.
- `backend-check.html`: isolated Treasurer login and RLS connection test page.

To test:
1. Put the Supabase **Publishable Key** (not Secret/service_role) in `supabase-config.js`.
2. Serve this branch over HTTPS or localhost.
3. Open `backend-check.html`, sign in with the Treasurer email/password, and confirm the profile shows role `treasurer`.

Important:
- This is a connection test scaffold, not yet the production multi-user ledger.
- The existing `index.html` still uses Local Storage. Do not record real association payments in multiple devices until database sync and migration tests are complete.
- Keep this work on the development branch until authentication, data mapping, RLS tests, and backup/recovery tests pass.
