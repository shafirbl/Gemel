# לוח ניהול השקעות — גמל נט

דשבורד אישי להשוואת קרנות פנסיה, גמל, השתלמות ופוליסות ביטוח.  
נתונים אמיתיים מ-[gemel-net.co.il](https://gemel-net.co.il) · 02/2026

---

## 🚀 פריסה על GitHub Pages (5 דקות)

### שלב 1 — צור Repository

1. היכנס ל-[github.com](https://github.com) וצור חשבון חינמי אם אין לך
2. לחץ **New repository**
3. תן שם: `gemel-dashboard` (או כל שם אחר)
4. בחר **Public** (נדרש ל-GitHub Pages חינמי)
5. לחץ **Create repository**

### שלב 2 — העלה את הקובץ

**אפשרות א׳ — דרך האתר (הכי קל):**
1. בתוך ה-repository, לחץ **Add file → Upload files**
2. גרור את `index.html` לחלון
3. לחץ **Commit changes**

**אפשרות ב׳ — דרך הטרמינל:**
```bash
git init
git add index.html
git commit -m "initial"
git remote add origin https://github.com/YOUR_USERNAME/gemel-dashboard.git
git push -u origin main
```

### שלב 3 — הפעל GitHub Pages

1. לך ל-**Settings** של ה-repository
2. בתפריט הצד לחץ **Pages**
3. תחת Source בחר **Deploy from a branch**
4. בחר branch: **main**, folder: **/ (root)**
5. לחץ **Save**
6. אחרי ~30 שניות תקבל URL: `https://YOUR_USERNAME.github.io/gemel-dashboard`

---

## 💾 סנכרון נתונים בין מכשירים

הדשבורד משתמש ב-**GitHub Gist** כדי לשמור את הנתונים שלך (מועדפים, תיק, הערות) ולסנכרן בין כל המכשירים.

### הגדרה חד-פעמית:

**1. צור Personal Access Token:**
- GitHub → Settings → Developer Settings → Personal Access Tokens → Tokens (classic)
- לחץ **Generate new token (classic)**
- תן שם: `gemel-dashboard`
- סמן הרשאה: ✅ **gist**
- לחץ **Generate token**
- **העתק את ה-token — הוא יוצג פעם אחת בלבד!**

**2. חבר בדשבורד:**
- פתח את הדשבורד → לחץ **⚙️ הגדרות**
- הדבק את ה-token
- לחץ **התחבר ושמור**
- Gist חדש ייווצר אוטומטית

**3. על מכשיר נוסף:**
- פתח הגדרות → הכנס אותו token + ה-Gist ID שנשמר
- לחץ **↓ טען מ-Gist**

מעכשיו כל שינוי נשמר אוטומטית ל-Gist בלחיצה.

---

## 📁 מבנה הפרויקט

```
gemel-dashboard/
└── index.html    ← כל הדשבורד בקובץ אחד
```

---

## 🔒 אבטחה

- ה-token שלך נשמר ב-localStorage של הדפדפן שלך בלבד — לא מועלה לשום שרת
- ה-Gist נוצר כ-**Private** (לא גלוי לאחרים)
- הקוד כולו רץ בדפדפן שלך, ללא שרת backend
