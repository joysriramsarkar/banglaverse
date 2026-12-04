# BanglaVerse (বাংলাভার্স)

বাংলা ভাষার জন্য একটি আধুনিক ওয়েব অ্যাপ — শব্দের অর্থ/ব্যবহার খোঁজা, বানান ও ব্যাকরণ যাচাই, উন্নত বাক্য-সংশোধন, নথি রূপান্তর এবং পছন্দের শব্দ সংরক্ষণ।

## ফিচার

- **শব্দ-অনুসন্ধান** — বাংলা শব্দের অর্থ, উদাহরণ ও ব্যাকরণ-তথ্য।
- **বানান যাচাই** — ভুল/সন্দেহজনক বানান শনাক্ত ও সংশোধনের পরামর্শ।
- **ব্যাকরণ যাচাই** — বাক্যের ব্যাকরণগত সমস্যা চিহ্নিতকরণ।
- **Advanced Correction** — দীর্ঘ লেখার বিস্তারিত সংশোধন।
- **Document Convert** — নথি রূপান্তর।
- **Favorites** — পছন্দের শব্দ সংরক্ষণ।

## প্রযুক্তি

- Next.js 15 (App Router) + React 18 + TypeScript
- Tailwind CSS + Radix UI / shadcn-ui
- Genkit + Google AI (Gemini)
- Firebase (auth/ডেটা, যেখানে ব্যবহৃত)

## চালানো

```bash
npm install
npm run dev        # http://localhost:9002
npm run build
npm test           # Jest
npm run typecheck
```

## গঠন

```
src/app/
  page.tsx                 # হোম / শব্দ-অনুসন্ধান
  spell-check/             # বানান যাচাই
  grammar-check/           # ব্যাকরণ যাচাই
  advanced-correction/     # উন্নত সংশোধন
  document-convert/        # নথি রূপান্তর
  favorites/               # সংরক্ষিত শব্দ
```

## নোট

- `.env.local`-এ Firebase/Google AI কনফিগ রাখুন; কখনো কমিট করবেন না।
- ডেটা/API কী ছাড়া কিছু ফিচার সীমিতভাবে কাজ করবে।
