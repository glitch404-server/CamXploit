# 📦 دليل نشر المشروع على GitHub

## خطوات النشر على GitHub

### 1️⃣ إنشاء مستودع جديد

1. اذهب إلى [GitHub.com](https://github.com)
2. انقر على الزر **"New"** (أعلى اليسار)
3. سمّ المستودع: **CamXploit**
4. اختر **Public** لجعل المشروع متاحاً للجميع
5. **لا تختر** "Initialize this repository with" لأن لدينا ملفات بالفعل
6. انقر **Create repository**

---

### 2️⃣ ربط المستودع المحلي

في المجلد `CamXploit` على جهازك، قم بتشغيل:

```bash
# إذا لم تكن قد هيأت Git بعد
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# أضفِ جميع الملفات
git add .

# أنشئ أول commit
git commit -m "Initial commit: CamXploit v2.0.2"

# أضفِ origin (استبدل username بـ glitch404-server)
git remote add origin https://github.com/glitch404-server/CamXploit.git

# ادفع الملفات إلى GitHub
git branch -M main
git push -u origin main
```

---

### 3️⃣ إعدادات GitHub المهمة

بعد الدفع، اذهب إلى إعدادات المستودع:

#### في تبويب **Settings**:

1. **General**:
   - تفعيل "Issues" ✅
   - تفعيل "Discussions" ✅
   - تفعيل "Wiki" (اختياري)

2. **Collaborators and teams**:
   - أضفِ أي متعاونين إذا أردت

3. **Pages** (اختياري - للموقع):
   - اختر Build and deployment من الفرع "main"

---

### 4️⃣ إضافة ملف يصف المشروع

#### `DESCRIPTION.md` (وصف بسيط):
```markdown
# CamXploit
أداة احترافية لكشف واختبار الكاميرات الأمنية المكشوفة على الإنترنت.
مصممة للبحث الأمني والاختبارات المأذون بها فقط.
```

---

### 5️⃣ إضافة Topics (العلامات)

في صفحة المستودع الرئيسية:
1. انقر على ⚙️ (في الأعلى)
2. أضفِ Topics مثل:
   - `security`
   - `cctv`
   - `camera`
   - `penetration-testing`
   - `reconnaissance`
   - `network-security`
   - `python`

---

## 🎯 ملفات مهمة لمستودع احترافي

✅ **README.md** - تم إنشاؤه ✓  
✅ **README_AR.md** - تم إنشاؤه ✓  
✅ **.gitignore** - تم إنشاؤه ✓  
✅ **LICENSE** - قد تحتاج إلى إضافته  
✅ **requirements.txt** - موجود بالفعل ✓  
✅ **CONTRIBUTING.md** - يمكن إضافته  

---

## 📄 إضافة LICENSE

### خيار 1: استخدام رخصة MIT (مشهورة وبسيطة)

أنشئ ملف `LICENSE`:

```
MIT License

Copyright (c) 2026 GLITCH

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 🔗 روابط مهمة

- **مستودعك**: https://github.com/glitch404-server/CamXploit
- **إنشاء Releases**: https://github.com/glitch404-server/CamXploit/releases/new
- **إعدادات المستودع**: https://github.com/glitch404-server/CamXploit/settings

---

## ✨ نصائح إضافية

1. **أضفِ شارات (Badges)** في README:
   ```markdown
   [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
   [![Python 3.6+](https://img.shields.io/badge/python-3.6+-blue.svg)](https://www.python.org/downloads/)
   [![GitHub stars](https://img.shields.io/github/stars/glitch404-server/CamXploit.svg)](https://github.com/glitch404-server/CamXploit)
   ```

2. **إنشاء Releases** للإصدارات المهمة:
   - انقر Release > Draft a new release
   - اكتب رقم الإصدار (مثل v2.0.2)
   - اكتب ملاحظات الإصدار

3. **تفعيل Discussions** للتفاعل مع المستخدمين

---

## ❓ الأسئلة الشائعة

**س: هل يمكنني تغيير الاسم لاحقاً؟**  
ج: نعم، لكن يجب تحديث الروابط المحلية:
```bash
git remote set-url origin https://github.com/glitch404-server/NAME_JADID.git
```

**س: كيف أضيف متعاونين؟**  
ج: في Settings > Collaborators > Add people

**س: كيف أحذف المستودع؟**  
ج: في Settings > Danger Zone > Delete this repository

---

بعد اتباع هذه الخطوات، سيكون لديك مستودع احترافي وجاهز! 🚀
