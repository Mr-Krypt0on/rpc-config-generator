# RPC Config Generator (rpc-config-generator)
سازنده پیکربندی Rich Presence دیسکورد با پیش‌نمایش زنده JSON و پریس‌های آماده.

## معرفی
این ابزار فرمی ساده برای ساخت شیء JSON مورد نیاز کلاینت‌های سازگار با ArRPC فراهم می‌کند؛ کافی است فیلدها را پر کنید تا خروجی JSON لحظه‌به‌لحظه در پنل پیش‌نمایش ساخته شود. چهار پریس آماده (گیمینگ، کدنویسی، تماشا و موسیقی) سرعت کار را بالا می‌برند و راهنمای کوتاهی معنی هر فیلد را توضیح می‌دهد. خروجی را می‌توانید کپی کنید یا به‌صورت فایل JSON دانلود کنید.

## ویژگی‌ها
- فیلدهای details و state با اعمال فوری روی پیش‌نمایش JSON
- کلید و متن هاور برای تصویر بزرگ و کوچک پروفایل
- سه حالت زمان: بدون timestamp، سپری‌شده از لحظه‌ای و باقی‌مانده تا لحظه‌ای
- تا دو دکمه با برچسب و آدرس برای نمایش در پروفایل
- چهار پریس آماده: Gaming، Coding، Watching و Music
- دکمه‌های کپی و دانلود JSON به‌صورت فایل presence-config.json
- راهنمای معنی هر فیلد برای استفاده با کلاینت‌های ArRPC

## اجرای محلی
فایل `index.html` را باز کنید — بدون نیاز به نصب، سرور یا هیچ وابستگی‌ای.

## انتشار روی GitHub Pages
1. یک ریپوی جدید با نام `rpc-config-generator` بسازید و فایل‌های این پوشه را آپلود کنید
2. در Settings بخش Pages، گزینه «Deploy from a branch» با Branch = main و پوشه / (root) را انتخاب کنید
3. بعد از یکی دو دقیقه سایت روی این آدرس فعال می‌شود: `https://<username>.github.io/rpc-config-generator/`

## ساخت Release
در تب Releases یک Release با تگ `v1.0.0` بسازید و هر سه فایل پوشه `release-assets/` را ضمیمه کنید:
- `rpc-config-generator-launcher.exe` : اجراکننده ویندوز
- `rpc-config-generator-portable.zip` : نسخه پرتابل
- `rpc-config-generator-launcher-source.zip` : سورس اجراکننده

## ساختار پروژه
```
rpc-config-generator/
├── index.html
├── README.md
├── LICENSE
├── start.bat
├── launcher/
│   └── launcher.c
└── release-assets/
```

## لایسنس
این پروژه تحت لایسنس MIT منتشر شده است (فایل LICENSE).
