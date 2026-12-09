# হিসাব বুক (Hisab Book)

ব্যক্তিগত টাকার লেনদেন হিসাবের অ্যাপ। একটি HTML ফাইলে সম্পূর্ণ, ডেটা ব্রাউজারের localStorage-এ থাকে।

## GitHub Pages-এ পাবলিশ করার নিয়ম
1. GitHub-এ নতুন repository খুলুন (যেমন `hisab-book`)।
2. এই জিপের সব ফাইল repository-র মূল ফোল্ডারে আপলোড করুন (`Add file → Upload files`)।
3. `Settings → Pages` এ যান। Source: **Deploy from a branch**, Branch: **main**, Folder: **/ (root)** বেছে Save করুন।
4. ১–২ মিনিট পর লিংক পাবেন: `https://<আপনার-ইউজারনেম>.github.io/hisab-book/`
5. ফোনে লিংকটি খুলে ব্রাউজারের মেনু থেকে "Add to Home screen" দিলে অ্যাপের মতো চলবে।

## ফাইল তালিকা
- `index.html` — মূল অ্যাপ (ভার্সন ৮)
- `manifest.webmanifest` — অ্যাপ ইনস্টলের তথ্য
- `sw.js` — অফলাইন ক্যাশ (service worker)
- `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` — অ্যাপ আইকন

নোট: ডেটা প্রতিটি ডিভাইস/ব্রাউজারে আলাদা থাকে। নিয়মিত ব্যাকআপ নিন।
