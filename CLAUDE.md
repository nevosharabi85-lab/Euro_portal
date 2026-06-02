# יורודרייב — פורטל ניהול הזמנות יבואן

## תיאור הפרויקט
פורטל ניהול פנימי לחברת **יורודרייב (EuroDrive)** — יבואן רכב ישראלי המנהל עסקאות מרוכזות מול יבואנים רשמיים.

## קובץ עיקרי
`eurodrive_orders.html` — אפליקציית Single Page Application מלאה (HTML + CSS + JS בקובץ אחד).

## טכנולוגיות
- **Vanilla JS** (ללא framework)
- **CSS Variables** — פלטת צבעים בהירה ומקצועית
- **localStorage** — שמירת כל הנתונים בדפדפן
- **SheetJS (xlsx)** — ייצוא/ייבוא Excel (CDN)
- **EmailJS** — שליחת קודי 2FA למייל (CDN, מנוטרל כרגע)
- **Web Crypto API** — הצפנת סיסמאות SHA-256

## מבנה הנתונים (localStorage keys)
```
ed_v6        → deals[]         עסקאות
ed_v6_upd    → updates[]       היסטוריית עדכוני הזמנות
ed_v7_goals  → targets[]       יעדים שנתיים
ed_pricelist → pricelist[]     מחירון שנטען
ed_users     → users[]         משתמשים מורשים
```

### Deal (עסקה מרוכזת)
```js
{
  id: string,
  dealNum: string,      // EUP-2025-001
  date: string,         // ISO date
  ic: number,           // קוד יבואן
  dealBonus: number,    // בונוס כולל מהיבואן (₪)
  notes: string,
  lines: DealLine[]
}
```

### DealLine (שורת דגם בעסקה)
```js
{
  id: string,
  model: string,        // שם הדגם
  commit: number,       // כמות להתחייבות
  ordered: number,      // כמות שהוזמנה (= שולמה)
  msrp: number,         // מחיר צרכן (₪)
  impDisc: number,      // הנחה מהיבואן (%)
  allocBonus: number,   // בונוס מוקצה לדגם מתוך dealBonus (₪)
  bs: BonusStatus       // סטטוס בונוס
}
type BonusStatus = 'ממתין' | 'בתהליך' | 'התקבל' | 'לא זכאי'
```

### Update (עדכון הזמנה)
```js
{
  id: string,
  dealId: string,
  dealNum: string,
  date: string,
  source: 'ידני' | 'excel',
  items: [{
    lineId: string,
    model: string,
    qty: number,
    collected: boolean,  // האם הרכב התקבל פיזית
    date: string
  }]
}
```

### User
```js
{
  id: string,
  username: string,
  email: string,
  passwordHash: string,  // SHA-256
  role: 'admin' | 'user',
  created: string,
  lastLogin: string
}
```

## חישובים מרכזיים
```js
netPurchase(l)  = Math.round(l.msrp * (1 - l.impDisc/100))  // מחיר עסקה
impDiscILS(l)   = Math.round(l.msrp * l.impDisc / 100)       // הנחה בשקלים
usedBonus(d)    = d.lines.reduce((a,l)=>a+(+l.allocBonus||0),0)
remainBonus(d)  = d.dealBonus - usedBonus(d)
```

## עמודים (Pages)
| ID | שם | תיאור |
|---|---|---|
| `dash` | לוח בקרה | KPIs + טבלת עסקאות + breakdown יבואנים + סטטוס בונוסים |
| `deals` | עסקאות | רשימה מלאה + חיפוש + פילטר יבואן |
| `detail` | פירוט עסקה | טבלת דגמים עם עריכה inline + ניהול בונוסים |
| `report` | דוחות | דוח עסקאות + דוח כלים שהתקבלו |
| `goals` | יעדים שנתיים | יעדים לפי יבואן + בונוסים פוטנציאליים |
| `update` | עדכון הזמנות | הזנת כמויות שהתקבלו + טעינת Excel |
| `users` | משתמשים | ניהול משתמשים (admin בלבד) |

## ניווט
```js
showPage('dash')  // מחליף עמוד
```

## AuthFlow
1. `initApp()` → `initUsers()` → `checkSession()`
2. Login: username + password → SHA-256 hash → compare → `showApp()`
3. 2FA: מוגדר אך **מנוטרל כרגע** — `doLogin()` מדלג על `sendOTP()`
4. Session: `sessionStorage.ed_session` (נמחק בסגירת טאב)

## משתמשים קיימים
| username | email | role | סיסמה |
|---|---|---|---|
| admin | — | admin | Admin123! |
| s.shemesh | s.shemesh@delekmotors.co.il | user | 0546999994 |
| y.zecer | y.zecer@delekmotors.co.il | user | 0547505004 |
| elad | elad@eurodrive.co.il | admin | 0509582825 |

## EmailJS (2FA) — מנוטרל
```js
const EJS_SVC = 'service_ggqb7df';
const EJS_TPL = 'template_ngiyc4e';
const EJS_KEY = '3ZEnIyuPtQ2o0qR5W';
// כדי להפעיל: ב-doLogin() — הסר את הכניסה הישירה והפעל await sendOTP(user)
```

## יבואנים (IMP array)
14 יבואנים: קודים 2,3,4,5,6,9,11,13,14,17,23,26,27,28
כולל: מאיר (וולוו), יוניון (טויוטה), כלמוביל (היונדאי/JAECOO), דלק (BMW), צ'מפיון (סקודה/אאודי), קרסו (צ'רי/ניסאן), טלקאר (קיה), חברת המזרח (לנד רובר), שלמה (BYD), גיאו מוביליטי (זיקר)

## עיצוב — CSS Variables
```css
--bg:    #EDF1F7   /* רקע ראשי */
--bg2:   #FFFFFF   /* כרטיסים */
--navy:  #0F1E38   /* טקסט ראשי + header */
--gold:  #9A6B00   /* הדגשות */
--ok:    #075C40   /* ירוק */
--warn:  #9A5000   /* כתום */
--err:   #A81E1E   /* אדום */
--bdr:   #BDC9DA   /* גבולות */
```
פונט: **Rubik** (Google Fonts) — תמיכה מלאה בעברית

## פיצ'רים עיקריים
- ✅ ניהול עסקאות מרוכזות עם דגמים
- ✅ הנחה % ← → ₪ מסונכרנים (יבואן → יורודרייב בלבד)
- ✅ ניהול בונוסים — חלוקה פרופורציונלית + עריכה ידנית
- ✅ מיון בכל העמודות (כל טבלה)
- ✅ דוח עסקאות + דוח כלים שהתקבלו
- ✅ יעדים שנתיים לפי יבואן
- ✅ עדכון הזמנות (ידני + Excel upload)
- ✅ מחירון upload (Excel) + auto-fill
- ✅ ייצוא Excel בכל מקום
- ✅ Login + 2FA ready (EmailJS)
- ✅ ניהול משתמשים (admin)
- ✅ RTL מלא, עברית

## מה עוד לפתח (Backlog)
- [ ] הפעלת 2FA (מוגדר, צריך רק לבטל הערה)
- [ ] גרסת React/Next.js עם DB אמיתי
- [ ] היסטוריית שינויים (audit log)
- [ ] dashboard charts (Recharts)
- [ ] תמיכה מרובת חברות / multi-tenant
- [ ] push notifications לאירועי בונוס
