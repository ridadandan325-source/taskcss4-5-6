# تعليمات رفع الملفات على Git

## خطوات رفع الملفات على GitHub:

افتح PowerShell أو Command Prompt في مجلد `task4` وقم بتنفيذ الأوامر التالية:

```bash
# الانتقال إلى المجلد
cd c:\Users\ridad\OneDrive\Pulpit\task4

# تهيئة Git
git init

# إضافة المستودع البعيد
git remote add origin https://github.com/ridadandan325-source/taskcss4-5-6.git

# إضافة جميع الملفات
git add .

# عمل commit
git commit -m "Initial commit: Add task4 and task5 files"

# تغيير اسم الفرع إلى main
git branch -M main

# رفع الملفات
git push -u origin main
```

**ملاحظة:** إذا طُلب منك اسم المستخدم وكلمة المرور، استخدم:
- **Username:** ridadandan325-source
- **Password:** Personal Access Token (ليس كلمة المرور العادية)

إذا كان المستودع فارغاً، قد تحتاج إلى استخدام:
```bash
git push -u origin main --force
```

## أو استخدم ملف batch:

يمكنك ببساطة النقر المزدوج على ملف `git-upload.bat` لتنفيذ جميع الأوامر تلقائياً.

