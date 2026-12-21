<p align="center"><img src="assets/banner.png" alt="Retail & Wholesale BI Dashboard" width="100%"></p>

<p align="center"><b>Not just displaying data: a management tool that shows where action is needed.</b></p>

<p align="center"><a href="mailto:revitalbm01@gmail.com?subject=%D7%AA%D7%99%D7%90%D7%95%D7%9D%20%D7%94%D7%93%D7%92%D7%9E%D7%94%3A%20%D7%93%D7%A9%D7%91%D7%95%D7%A8%D7%93%20%D7%A0%D7%99%D7%94%D7%95%D7%9C%D7%99"><img src="https://img.shields.io/badge/%E2%9C%89%20Live%20demo-by%20appointment%20%C2%B7%20email%20me-22c5e8?style=for-the-badge" alt="Live demo by appointment: email me"></a></p>

<p align="center" dir="rtl"><b>הדגמה חיה בתיאום מראש:</b> <a href="mailto:revitalbm01@gmail.com?subject=%D7%AA%D7%99%D7%90%D7%95%D7%9D%20%D7%94%D7%93%D7%92%D7%9E%D7%94%3A%20%D7%93%D7%A9%D7%91%D7%95%D7%A8%D7%93%20%D7%A0%D7%99%D7%94%D7%95%D7%9C%D7%99">revitalbm01@gmail.com</a></p>

<p align="center"><img src="screenshots/overview.png" alt="The dashboard: management overview" width="100%"><br><sub>Fictional data · נתונים בדויים</sub></p>

<p align="center">
<img src="https://img.shields.io/badge/status-in%20production-2ea44f" alt="status: in production">
<img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/Oracle%20SQL-F80000?logo=oracle&logoColor=white" alt="Oracle SQL">
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">
<img src="https://img.shields.io/badge/Cloudflare%20Pages-F38020?logo=cloudflare&logoColor=white" alt="Cloudflare Pages">
<img src="https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black" alt="Power BI">
</p>

<p align="center"><a href="#he"><b>עברית</b></a> · <a href="#english"><b>English</b></a></p>

<a id="he"></a>
<div dir="rtl">

## בקצרה

| | |
|---|---|
| **הלקוח** | חברת קמעונאות וסיטונאות עם כמה סניפים (שם הלקוח חסוי) |
| **התפקיד שלי** | ניתוח עסקי, בניית מודל הנתונים, פיתוח והטמעה, מקצה לקצה |
| **מקור הנתונים** | מערכת ה-ERP של החברה (מסד Oracle), בקריאה בלבד |
| **סטטוס** | בשימוש יומיומי של ההנהלה |
| **תוצאה מרכזית** | במקום דוח BI כבד שהראה את אתמול: תמונת מצב שמתעדכנת כל 15 דקות, והחריגות שדורשות החלטה עולות מעצמן |

## האתגר העסקי

כדי להבין מה קורה בעסק, ההנהלה הסתמכה על דוח BI כבד. הוא נפתח לאט, הראה במקרה הטוב את מצב אתמול, וענה על השאלה "מה קרה" אבל לא על "מה דורש את תשומת הלב שלי עכשיו".

היה צורך בתמונה מהירה שמתעדכנת כל הזמן, עם **מספרים זהים לדוח המאושר** שכבר סמכו עליו, וגם עם הדוחות שלא היו בכלי ה-BI.

## הפתרון

חיבור בקריאה בלבד ל-ERP מזין תהליך נתונים ב-Python שרץ כל לילה, במהלך היום, וכל 15 דקות למכירות של היום. התוצאות מתפרסמות בדשבורד מאובטח שמחזיק נתונים מצטברים בלבד.

כל כלל חישוב פוענח ונבדק מול דוח ה-BI המאושר: רווחיות גולמית, הנחות ספקים, עמלות שוברים, פריטי מקדמה, ספקים מקומיים מול ייבוא ועלות האתר.

## יכולות מרכזיות

- **תמונת מצב ניהולית שמתעדכנת כל 15 דקות:** המדדים והמגמות העיקריים במבט אחד
- **ניתוח בחיתוכים גמישים:** לפי סניף, ספק, קבוצת מוצר ותת קטגוריה, מקומי מול ייבוא, ודוח רווח והפסד עם השוואה בין תקופות
- **20 עמודי דוחות** שנבנו מחדש מדוח ה-BI: מבט שנתי וחודשי, סניפים, ספקים, קטגוריות, רכש, מלאי, רווח והפסד, תשלומים וקובייה חופשית
- **זיהוי חריגות:** מוצרים שדורשים החלטה, כמו מלאי עודף, מוצר שלא נמכר חצי שנה, סיכון לחוסר במלאי, או מוצר שאזל בזמן שהוא עוד נמכר
- **ניתוח החזרות:** דוח שלא היה בכלי ה-BI
- **יום נוכחי:** 7 הימים האחרונים עד לרבע השעה האחרונה, מול יום ממוצע באותה שעה
- **בקרת נתונים אוטומטית:** אחרי כל ריצה 6 בדיקות מוודאות שהנתונים שלמים, תואמים לקבלות ב-ERP, ושחודשים סגורים לא זזו
- **בלי תלות בכלי ה-BI בזמן ריצה:** טבלאות שהיו קיימות רק שם הועברו לקובצי Excel מתוחזקים
- סינון בכל דוח וייצוא ל-Excel מכל טבלה

## איך זה עובד

```mermaid
flowchart LR
    A[(ERP<br/>Oracle, קריאה בלבד)] --> B[תהליך Python<br/>לילי · יומי · כל 15 דקות]
    M[טבלאות Excel מתוחזקות<br/>הנחות, עמלות, תקנים] --> B
    B --> C{בקרה אוטומטית<br/>6 בדיקות נתונים}
    C --> D[קובצי נתונים מצטברים]
    D --> E[דשבורד מאובטח<br/>מוגן בסיסמה]
    E --> F[החלטות הנהלה]
```

## הערך העסקי

- **מקור מספרים אחד שאפשר לסמוך עליו**, שמתעדכן לאורך היום בלי לפתוח את כלי ה-BI
- **החריגות עולות מעצמן** במקום להתחבא בתוך טבלאות
- **איכות נתונים מובנית:** הבקרה האוטומטית תופסת בעיות לפני שמישהו מסתמך על מספר שגוי

## אבטחה ופרטיות

- גישה ל-ERP בקריאה בלבד. פרטי ההתחברות שמורים במנהל האישורים של מערכת ההפעלה, לא בקבצים
- הדשבורד מחזיק נתונים מצטברים בלבד: בלי פרטי לקוחות ובלי שמות אנשי מכירות
- האתר וקובצי הנתונים נעולים מאחורי התחברות. פרטי ההתחברות שמורים בהגדרות המוצפנות של שירות האחסון

## הדגמה חיה

**לתיאום הדגמה חיה: [revitalbm01@gmail.com](mailto:revitalbm01@gmail.com?subject=%D7%AA%D7%99%D7%90%D7%95%D7%9D%20%D7%94%D7%93%D7%92%D7%9E%D7%94%3A%20%D7%93%D7%A9%D7%91%D7%95%D7%A8%D7%93%20%D7%A0%D7%99%D7%94%D7%95%D7%9C%D7%99)**

בהדגמה רואים את הקוד האמיתי של הדשבורד רץ על **נתונים בדויים**: הרשת, הסניפים, הספקים, המוצרים וכל המספרים מומצאים, והיקף הנתונים מותאם לעסק קטן. החיבור ל-ERP של החברה לא נכלל בדמו.

| סקירה כללית | זיהוי חריגות |
|---|---|
| <img src="screenshots/overview.png" alt="סקירה כללית"> | <img src="screenshots/exceptions.png" alt="זיהוי חריגות"> |

## טכנולוגיות

Python · Oracle SQL · JavaScript · HTML/CSS · Cloudflare Pages · Excel · Power BI (לאימות המספרים)

</div>

---

<a id="english"></a>

## At a glance

| | |
|---|---|
| **Client** | Multi-branch retail & wholesale company (name withheld) |
| **My role** | Business analysis, data modeling, development and delivery, end to end |
| **Data source** | The company's ERP (Oracle database), read-only |
| **Status** | In daily use by management |
| **Key result** | Instead of a heavy BI report that showed yesterday: a picture that updates every 15 minutes, and the exceptions that need a decision surface on their own |

## The business challenge

Management relied on a heavy BI report to understand the business. Opening it was slow, it showed yesterday's picture at best, and it answered "what happened" but not "what needs my attention now".

They needed a fast, always-updated view with **numbers identical to the validated report** they already trusted, plus the reports the BI tool never had.

## The solution

A read-only connection to the ERP feeds a Python data pipeline that runs hourly, nightly and every 15 minutes for today's sales. The results are published to a secure web dashboard that holds aggregated data only.

Every calculation rule was reverse-engineered and verified against the company's validated BI report: gross margin, supplier discounts, voucher commissions, deposit items, local vs. import suppliers, and website cost.

## Key capabilities

- **Management overview updated every 15 minutes:** main KPIs and trends at a glance
- **Flexible analysis:** by branch, supplier, product group and sub-category, local vs. import, and a P&L with period-over-period comparison
- **20 report pages** rebuilt from the BI report: annual and monthly view, branches, suppliers, categories, purchasing, inventory, P&L, payments, and a free-form cube
- **Exception detection:** products that need a decision, such as excess stock, no sales for 6 months, stock-out risk, or sold out while still selling
- **Returns analysis:** a report the BI tool did not have
- **Today view:** the last 7 days up to the last 15 minutes, compared with an average day at the same hour
- **Automatic data control:** after every run, 6 checks confirm the data is complete, matches the ERP receipts, and closed months did not move
- **No runtime dependency on the BI tool:** tables that existed only there were moved to maintained Excel files
- Filters on every report and export to Excel on every table

## How it works

```mermaid
flowchart LR
    A[(ERP<br/>Oracle, read-only)] --> B[Python pipeline<br/>hourly · nightly · every 15 min]
    M[Maintained Excel tables<br/>discounts, commissions, standards] --> B
    B --> C{Automatic control<br/>6 data checks}
    C --> D[Aggregated data files]
    D --> E[Secure web dashboard<br/>password-protected]
    E --> F[Management decisions]
```

## Business value

- **One trusted source of numbers**, updated through the day, without opening the BI tool
- **Exceptions surface on their own** instead of hiding inside tables
- **Built-in data quality:** problems are caught by the automatic control before anyone relies on a wrong number

## Security and privacy

- Read-only access to the ERP. Credentials are stored in the operating system's credential manager, not in files
- The dashboard holds aggregated data only: no customer details and no salespeople's names
- Site and data files are locked behind a login. Credentials are kept in the host's encrypted settings

## Live demo by appointment

**To book a live demo: [revitalbm01@gmail.com](mailto:revitalbm01@gmail.com?subject=%D7%AA%D7%99%D7%90%D7%95%D7%9D%20%D7%94%D7%93%D7%92%D7%9E%D7%94%3A%20%D7%93%D7%A9%D7%91%D7%95%D7%A8%D7%93%20%D7%A0%D7%99%D7%94%D7%95%D7%9C%D7%99)**

The demo shows the real dashboard code running on **fictional data**: the chain, stores, suppliers, products and every number are invented, and the data is sized to a small business. The connection to the company's ERP is not part of the demo.

| Management overview | Exception detection |
|---|---|
| <img src="screenshots/overview.png" alt="Management overview"> | <img src="screenshots/exceptions.png" alt="Exception detection"> |

## Tech stack

Python · Oracle SQL · JavaScript · HTML/CSS · Cloudflare Pages · Excel · Power BI (for validating the numbers)

---

> **Confidentiality:** this repository is a case study. The production code and the client's data are private.

**Revital Ben Moshe** · AI Business Solutions · [GitHub](https://github.com/Revital-Ben-Moshe) · revitalbm01@gmail.com
