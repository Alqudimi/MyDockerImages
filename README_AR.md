<div dir="rtl">

# MyDockerImages

[![CI](https://github.com/Alqudimi/MyDockerImages/actions/workflows/ci.yml/badge.svg)](https://github.com/Alqudimi/MyDockerImages/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/Alqudimi/MyDockerImages/blob/main/LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/Alqudimi/MyDockerImages?style=social)](https://github.com/Alqudimi/MyDockerImages/stargazers)
[![GitHub issues](https://img.shields.io/github/issues/Alqudimi/MyDockerImages)](https://github.com/Alqudimi/MyDockerImages/issues)

**صور Docker جاهزة: llama.cpp مع Qwen3-0.6B مع compose واختبارات**

Ready-to-use Docker images: llama.cpp with Qwen3-0.6B (Q4_K_M) + compose + tests

> بناء وصيانة [Abdulaziz Mohammed Alqudimi](https://github.com/Alqudimi) — Alqudimi Technology · abodx1234freey@gmail.com

---

## جدول المحتويات

- [نظرة عامة](#نظرة-عامة)
- [الميزات الرئيسية](#الميزات-الرئيسية)
- [كيف يعمل](#كيف-يعمل)
- [البدء السريع](#البدء-السريع)
  - [المتطلبات](#المتطلبات)
  - [التثبيت](#التثبيت)
  - [الاستخدام](#الاستخدام)
- [بنية المشروع](#بنية-المشروع)
- [التوثيق](#التوثيق)
- [المساهمة](#المساهمة)
- [الأمان](#الأمان)
- [الترخيص](#الترخيص)
- [الدعم](#الدعم)

## نظرة عامة

A collection of ready-to-use Docker images: currently llama.cpp serving Qwen3-0.6B (Q4_K_M GGUF) with a Dockerfile, compose.yaml, .dockerignore, test-api.sh smoke test, and a per-image README.

**MyDockerImages** أحد مشاريع مجموعة [Alqudimi](https://github.com/Alqudimi?tab=repositories) — ذكاء اصطناعي، معالجة لغة عربية، أدوات مطورين، وهندسة قائمة على الأدلة. هذا المستودع يخدم مجال **devops** وهو من نوع **collection**.

**التقنيات المستخدمة:** Docker · llama.cpp · Qwen3-0.6B GGUF

## الميزات الرئيسية

- صورة llama.cpp قابلة للتكرار لخدمة Qwen3-0.6B
- compose.yaml للتشغيل بأمر واحد
- اختبار دخان test-api.sh على الخادم العامل
- README لكل صورة يوثق البناء والاستخدام
- صورة مصغرة عبر .dockerignore

## كيف يعمل

Each subfolder is one publishable image: build context, compose service, smoke test, and docs. Start it with docker compose up, then verify with the included test script.

## البدء السريع

### المتطلبات

- عارض ماركداون أو GitHub نفسه

### التثبيت

```bash
cd llama.cpp/Qwen3-0.6B_Q4_K_M
docker compose up -d
```

### الاستخدام

```bash
bash test-api.sh
```

## بنية المشروع

| المسار | الغرض |
|---|---|
| `llama.cpp/Qwen3-0.6B_Q4_K_M/` | Image: Dockerfile, compose.yaml, test-api.sh, README.md |

## التوثيق

| المستند | اللغة | الغرض |
|---|---|---|
| [README_AR.md](README_AR.md) | العربية | هذا الملف — الدليل العربي الشامل |
| [README.md](README.md) | English | Project overview in English |
| [docs/GUIDE_AR.md](docs/GUIDE_AR.md) | العربية | الدليل الكامل خطوة بخطوة |
| [docs/GUIDE.md](docs/GUIDE.md) | English | Complete step-by-step guide |
| [docs/FAQ.md](docs/FAQ.md) | عربي + English | الأسئلة الشائعة |
| [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | عربي + English | حل المشاكل الشائعة |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | English | تصميم النظام |
| [docs/SETUP.md](docs/SETUP.md) | English | التهيئة التفصيلية |
| [CONTRIBUTING.md](CONTRIBUTING.md) | English | دليل المساهمة |
| [SECURITY.md](SECURITY.md) | English | سياسة الأمان |

## المساهمة

المساهمات مرحب بها! اقرأ [CONTRIBUTING.md](CONTRIBUTING.md) لمعرفة سير العمل والمعايير. نُقدّر بشكل خاص مساهمات التوثيق بالعربية والإنجليزية معاً.

1. اعمل Fork للمستودع
2. أنشئ فرعاً (`git checkout -b feature/amazing`)
3. ارفع تغييراتك (`git commit -m "إضافة: ميزة رائعة"`)
4. ادفع الفرع (`git push origin feature/amazing`)
5. افتح Pull Request

## الأمان

وجدت مشكلة أمنية؟ اقرأ [SECURITY.md](SECURITY.md) — أبلغ عنها بشكل خاص فقط، وليس عبر المشاكل العامة.

## الترخيص

مرخص بموجب **رخصة MIT** — راجع [LICENSE](LICENSE) للنص الكامل.

```
MIT License — Copyright (c) 2026 Abdulaziz Mohammed Alqudimi
```

## الدعم

- 📖 راجع [التوثيق](#التوثيق) و[الأسئلة الشائعة](docs/FAQ.md) أولاً
- 🐛 [افتح مشكلة](../../issues/new/choose) للأخطاء أو طلبات الميزات
- 📧 راسل المشرف: abodx1234freey@gmail.com
- ⭐ امنح المستودع نجمة إذا ساعدك

---

**[⬆ العودة للأعلى](#readme)**

صُنع بـ ❤️ بواسطة [Abdulaziz Mohammed Alqudimi](https://github.com/Alqudimi) · [Alqudimi Technology](https://github.com/Alqudimi)

</div>
