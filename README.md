# Rotating Bot Status — Cycle Through Messages

> Discord.js code that cycles the bot's status through several messages (Playing / Watching / Listening) automatically, with optional random order and {members} / {servers} placeholders that become real numbers.

[🌐 Live page / صفحة المشروع](https://ahmadds.qzz.io/w/rotating-status)

**Language:** JavaScript  
`Discord` `discord.js` `Status` `Presence` `Bot` `Code`

## 🚀 Setup
1. Copy the code into a `ready.js` file inside the `events` folder of your bot project
2. Edit the `statuses` list with the texts and types you want; you can write `{members}` or `{servers}` inside the text
3. Change `INTERVAL` for the rotation time and `RANDOM` for random order
4. Make sure your event handler supports the `ready` event
5. Start it with the {{Run command}}

```bash
# Run command
node index.js
```

## 🚀 طريقة التشغيل
1. انسخ الكود وضعه في ملف `ready.js` داخل مجلد `events` في مشروع البوت
2. عدّل قائمة `statuses` بالنصوص والأنواع اللي تبغاها، وتقدر تكتب `{members}` أو `{servers}` داخل النص
3. غيّر `INTERVAL` لمدة التبديل و`RANDOM` للترتيب العشوائي
4. تأكد إن نظام تحميل الأحداث يدعم حدث ready
5. شغّل المشروع عن طريق {{أمر التشغيل}}

## 💻 Code

See [`ready.js`](ready.js).

## 📝 بالعربي

**كود حالة بوت متغيرة**

كود Discord.js يبدّل حالة البوت بين عدة رسائل (Playing / Watching / Listening) تلقائياً، مع ترتيب عشوائي اختياري ومتغيرات {members} و{servers} تتحول لأرقام حقيقية.

---
Made with ❤️ — more projects at https://ahmadds.qzz.io

📦 [All versions / كل الإصدارات](https://github.com/lnmx7/rotating-status/releases)
