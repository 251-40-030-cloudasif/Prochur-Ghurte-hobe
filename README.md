# প্রচুর ঘুরতে হবে — Explore Bangladesh

বাংলাদেশের ভ্রমণ গন্তব্য, ট্যুর প্যাকেজ, স্থানীয় খাবার এবং ভ্রমণের গল্প নিয়ে তৈরি বাংলা/ইংরেজি ভ্রমণ-বিষয়ক ওয়েবসাইট।

**Original Vercel website:** https://prochur-ghurte-hobe.vercel.app/

## Files

- `index.html` — সম্পূর্ণ ওয়েবসাইটের HTML, CSS এবং JavaScript। আলাদা লোকাল JavaScript বা CSS ফাইলের প্রয়োজন নেই।
- `.nojekyll` — GitHub Pages-এ সরাসরি static site publish করার সুবিধার্থে।

ছবিগুলো Wikimedia Commons-এর URL থেকে এবং ফন্ট Google Fonts থেকে আসে। এগুলো ইন্টারনেট-নির্ভর; `index.html`-এ অন্য কোনো লোকাল asset path নেই।

## GitHub Pages-এ পাবলিশ

1. Repository-এর **Settings → Pages** খুলুন।
2. **Build and deployment → Source: Deploy from a branch** নির্বাচন করুন।
3. **Branch: main** এবং **Folder: /(root)** নির্বাচন করে **Save** চাপুন।
4. GitHub Pages চালু হলে সম্ভাব্য URL: https://251-40-030-cloudasif.github.io/Prochur-Ghurte-hobe/

কোনো npm install বা build command প্রয়োজন নেই।

## Local preview

Repository ফোল্ডার থেকে `python -m http.server 8000` চালিয়ে `http://localhost:8000/` খুলুন।

## গুরুত্বপূর্ণ সীমাবদ্ধতা

এই সাইটটি একটি **educational travel concept / demo**। Trip Planner-এর অনুরোধ বাস্তব কোনো ট্রাভেল এজেন্সিতে পাঠানো হয় না; কোনো বুকিং বা পেমেন্ট নিশ্চিত হয় না। বাস্তব বুকিং চালু করতে সার্ভার, ডেটাবেজ, নোটিফিকেশন ও পেমেন্ট ইন্টিগ্রেশন প্রয়োজন।
