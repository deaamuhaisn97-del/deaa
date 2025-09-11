<<<<<<< HEAD⚙️ المتطلبات الأساسية

* حساب على **BotCity Maestro Orchestrator** مع معرف البوت (`botId`) [](https://documentation.botcity.dev/how-to/github-action-bot/).

* معرف تقنية البوت (`technology`) مثل `python` أو `java` [](https://documentation.botcity.dev/how-to/github-action-bot/).

* هيكلة مشروع تحتوي على مجلد `.github/workflows` [](https://documentation.botcity.dev/how-to/github-action-bot/).

📁 هيكلة الملفات
----------------

text

your-repo/│├── .github/│   └── workflows/│       └── update_bot.yml   # ملف Workflow الأساسي│├── build.sh                 # سكريبت بناء البوت (اختياري)└── src/                    # الكود المصدري للبوت
🚀 معادلة الربط الكاملة (update_bot.yml)
----------------------------------------

yaml

name: Update Bot on Push to Main

on:
  push:
    branches: [ main ]

jobs:
  update-bot:
    runs-on: ubuntu-latest    steps:
      - name: Checkout code        uses: actions/checkout@v4      - name: Set up Python        uses: actions/setup-python@v4        with:
          python-version: '3.10'
      - name: Install dependencies        run: pip install -r requirements.txt      - name: Build bot artifact        run: chmod +x build.sh && ./build.sh      - name: Update Bot in Maestro        uses: botcity-dev/botcity-ci-cd-pipeline-utils@v1        with:
          action: 'update'
          botId: ${{ secrets.BOT_ID }}
          technology: 'python'
          botPath: 'dist/bot.zip'
        env:
          MAESTRO_LOGIN: ${{ secrets.MAESTRO_LOGIN }}
          MAESTRO_SERVER: ${{ secrets.MAESTRO_SERVER }}
          MAESTRO_KEY: ${{ secrets.MAESTRO_KEY }}
🔧 ملف البناء ([build.sh](https://build.sh/))
---------------------------------------------

bash

#!/bin/bash

# إنشاء مجلد للتوزيع

mkdir -p dist

# تجميع ملفات البوت (مثال لبايثون)

zip -r dist/bot.zip src/ requirements.txt
🔐 إعداد Secrets في GitHub
--------------------------

1. اذهب إلى `Repository Settings > Secrets and variables > Actions`

2. أضف الأسرار التالية:
   
   * `BOT_ID`: المعرف الفريد للبوت في Maestro
   
   * `MAESTRO_LOGIN`: اسم المستخدم لـ BotCity Maestro
   
   * `MAESTRO_SERVER`: عنوان URL لخادم Maestro
   
   * `MAESTRO_KEY`: مفتاح API للوصول إلى Maestro [](https://documentation.botcity.dev/how-to/github-action-bot/)

📋 معادلة متقدمة للنشر والإصدار
-------------------------------

yaml

name: Deploy and Release Bot

on:
  release:
    types: [published]

jobs:
  deploy-bot:
    runs-on: ubuntu-latest    steps:
      - name: Checkout code        uses: actions/checkout@v4      - name: Build bot        run: chmod +x build.sh && ./build.sh      - name: Deploy to Maestro        uses: botcity-dev/botcity-ci-cd-pipeline-utils@v1        with:
          action: 'deploy'
          botId: ${{ secrets.BOT_ID }}
          technology: 'python'
          botPath: 'dist/bot.zip'
          version: ${{ github.event.release.tag_name }}
          repositoryLabel: 'my-bot-repo'
        env:
          MAESTRO_LOGIN: ${{ secrets.MAESTRO_LOGIN }}
          MAESTRO_SERVER: ${{ secrets.MAESTRO_SERVER }}
          MAESTRO_KEY: ${{ secrets.MAESTRO_KEY }}

Diagram

Code
💡 نصائح مهمة
-------------

1. **تأكد من صحة المسارات** في `botPath` وتوافقها مع output بناءك [](https://documentation.botcity.dev/how-to/github-action-bot/)

2. **اختبر العملية محلياً** قبل تطبيقها على GitHub [](https://benriemer.medium.com/github-actions-basics-hands-on-tutorial-2700ebe368df)

3. **استخدم الـ Secrets** لأي بيانات حساسة [](https://documentation.botcity.dev/how-to/github-action-bot/)

4. **خصص الإصدارات** باستخدام `github.event.release.tag_name` [](https://documentation.botcity.dev/how-to/github-action-bot/)

🔍 مراقبة النتائج
-----------------

1. اذهب إلى `Actions` في مستودع GitHub

2. اضغط على Workflow المطلوب لرؤية السجلات [](https://benriemer.medium.com/github-actions-basics-hands-on-tutorial-2700ebe368df)

3. تحقق من BotCity Maestro للتأكد من تحديث البوت [](https://documentation.botcity.dev/how-to/github-action-bot/)

هذه المعادلة توفر أساساً متيناً لأتمتة نشر وتحديث البوت الخاص بك. يمكنك التعديل عليها حسب تقنية البوت والمتطلبات الخاصة بك [](https://documentation.botcity.dev/how-to/github-action-bot/).

# deaa

=======

# deaa# نظام إدارة الأعمال - Deaa System

نظام مخصص لإدارة عمليات البيع، التوصيل، والتحكم المالي في بيئة متعددة الفروع، مصمم خصيصًا ليتماشى مع السياق الأردني المحلي.

## 🧩 المميزات الرئيسية

- إدارة الفروع والمستخدمين بصلاحيات متعددة
- تتبع الطلبات وحساب رسوم التوصيل
- تقارير مالية يومية وأسبوعية وشهرية
- دعم طرق دفع متعددة (نقدي، بطاقة، محفظة)
- منطق محلي للتوصيل والمصاريف التشغيلية

## 🗃️ هيكل المشروع

- `database/` : ملفات SQL لإنشاء الجداول والعلاقات
- `logic/` : سكربتات العمليات والتقارير
- `docs/` : توثيق النظام وشرح الصلاحيات
- `ui/` : نماذج أولية للواجهات المقترحة

## 🚀 طريقة التشغيل

1. استيراد قاعدة البيانات من `database/schema.sql`
2. إدخال بيانات تجريبية من `sample_data.sql`
3. تنفيذ منطق التقارير من `reporting_logic.sql`

## 🛠️ جاري التطوير

هذا المشروع في مرحلة النموذج الأولي، ويتم تحديثه بناءً على ملاحظات المستخدمين الفعليين.

---

© 2025 دعاء المحيسن

> > > > > > > f2101f18be610523746c8ab0fef2fc6fd7fd101e
