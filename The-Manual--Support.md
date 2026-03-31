这是一个为你量身定制的单文件 HTML 代码。你可以直接将这段代码复制并保存为 `index.html`，然后推送到你的 GitHub Pages 仓库中。

在这份代码中，我做了以下几个专门的优化：
1. **原生支持深色模式 (Dark Mode)**：自动跟随用户的系统主题（白天白底黑字，晚上黑底白字），完全契合 The Manual 的硬核极简调性。
2. **RTL 完美排版**：通过在对应的 `<div>` 标签中加入 `dir="rtl"` 和对应的 `lang` 属性，浏览器会自动且完美地将阿拉伯语、波斯语和希伯来语从右向左对齐排版。
3. **移动端自适应**：加入了 Viewport 标签，在手机浏览器中打开依然能保持舒适的阅读边距。

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Manual - Support</title>
    <style>
        /* 极简字体与系统自适应 */
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            line-height: 1.6;
            margin: 0;
            padding: 20px;
            color: #333;
            background-color: #f9f9f9;
        }
        
        /* 深色模式支持 */
        @media (prefers-color-scheme: dark) {
            body {
                color: #e0e0e0;
                background-color: #121212;
            }
            a {
                color: #4da6ff;
            }
            hr {
                border-top: 1px solid #333;
            }
        }

        a {
            color: #0066cc;
            text-decoration: none;
        }
        
        a:hover {
            text-decoration: underline;
        }

        .container {
            max-width: 600px;
            margin: 0 auto;
            padding: 20px;
        }

        .lang-section {
            margin-bottom: 40px;
        }

        h1 {
            font-size: 1.8em;
            margin-bottom: 10px;
        }

        h2 {
            font-size: 1.2em;
            margin-top: 25px;
            margin-bottom: 10px;
        }

        p {
            margin-bottom: 15px;
        }

        hr {
            border: 0;
            border-top: 1px solid #eaeaea;
            margin: 40px 0;
        }

        .footer {
            text-align: center;
            font-size: 0.9em;
            color: #888;
            margin-top: 50px;
        }
    </style>
</head>
<body>

<div class="container">

    <div class="lang-section" dir="ltr" lang="en">
        <h1>The Manual Support</h1>
        <p>The Manual is an offline emergency reference app for iPhone and iPad.</p>
        
        <h2>Contact</h2>
        <p>For questions, bug reports, or feedback, email:<br>
        <a href="mailto:lesterliu6@foxmail.com">lesterliu6@foxmail.com</a></p>
        
        <h2>Medical information</h2>
        <p>The app includes first-aid and safety topics. It is not a substitute for professional medical advice. Authoritative sources and a full disclaimer are linked inside the app under Settings &rarr; Medical disclaimer &amp; sources.</p>
        
        <h2>Privacy</h2>
        <p>See Privacy information (summary). The app does not require an account; camera and location are used only for the features described in the app and on the App Store.</p>
    </div>

    <hr>

    <div class="lang-section" dir="rtl" lang="ar">
        <h1>دعم The Manual</h1>
        <p>The Manual هو تطبيق مرجعي للطوارئ يعمل بدون إنترنت لأجهزة iPhone و iPad.</p>
        
        <h2>الاتصال</h2>
        <p>للأسئلة، أو الإبلاغ عن الأخطاء، أو الملاحظات، راسلنا عبر البريد الإلكتروني:<br>
        <a href="mailto:lesterliu6@foxmail.com">lesterliu6@foxmail.com</a></p>
        
        <h2>المعلومات الطبية</h2>
        <p>يتضمن التطبيق موضوعات حول الإسعافات الأولية والسلامة. ولكنه ليس بديلاً عن الاستشارة الطبية المتخصصة. يتم توفير روابط للمصادر الموثوقة وإخلاء المسؤولية الكامل داخل التطبيق ضمن الإعدادات &larr; إخلاء المسؤولية الطبية والمصادر (Settings &rarr; Medical disclaimer &amp; sources).</p>
        
        <h2>الخصوصية</h2>
        <p>راجع معلومات الخصوصية (ملخص). لا يتطلب التطبيق إنشاء حساب؛ يتم استخدام الكاميرا والموقع فقط للميزات الموضحة في التطبيق وعلى App Store.</p>
    </div>

    <hr>

    <div class="lang-section" dir="rtl" lang="fa">
        <h1>پشتیبانی The Manual</h1>
        <p>The Manual یک برنامه مرجع اضطراری آفلاین برای iPhone و iPad است.</p>
        
        <h2>تماس با ما</h2>
        <p>برای سؤالات، گزارش اشکالات یا بازخورد، ایمیل بزنید:<br>
        <a href="mailto:lesterliu6@foxmail.com">lesterliu6@foxmail.com</a></p>
        
        <h2>اطلاعات پزشکی</h2>
        <p>این برنامه شامل موضوعات کمک‌های اولیه و ایمنی است، اما جایگزینی برای مشاوره پزشکی حرفه‌ای نیست. منابع معتبر و سلب مسئولیت کامل در داخل برنامه در بخش تنظیمات &larr; سلب مسئولیت پزشکی و منابع (Settings &rarr; Medical disclaimer &amp; sources) پیوند داده شده‌اند.</p>
        
        <h2>حریم خصوصی</h2>
        <p>به اطلاعات حریم خصوصی (خلاصه) مراجعه کنید. این برنامه نیازی به حساب کاربری ندارد؛ از دوربین و موقعیت مکانی فقط برای ویژگی‌های توضیح داده شده در برنامه و App Store استفاده می‌شود.</p>
    </div>

    <hr>

    <div class="lang-section" dir="rtl" lang="he">
        <h1>תמיכה - The Manual</h1>
        <p>The Manual היא אפליקציית עזר לשעת חירום ללא צורך באינטרנט עבור iPhone ו-iPad.</p>
        
        <h2>יצירת קשר</h2>
        <p>לשאלות, דיווח על תקלות או משוב, שלחו דוא"ל לכתובת:<br>
        <a href="mailto:lesterliu6@foxmail.com">lesterliu6@foxmail.com</a></p>
        
        <h2>מידע רפואי</h2>
        <p>האפליקציה כוללת נושאי עזרה ראשונה ובטיחות. היא אינה מהווה תחליף לייעוץ רפואי מקצועי. מקורות מוסמכים והצהרת פטור מאחריות מלאה מקושרים בתוך האפליקציה תחת הגדרות &larr; פטור מאחריות רפואית ומקורות (Settings &rarr; Medical disclaimer &amp; sources).</p>
        
        <h2>פרטיות</h2>
        <p>ראו מידע על פרטיות (תקציר). האפליקציה אינה דורשת חשבון; השימוש במצלמה ובמיקום נעשה רק עבור התכונות המתוארות באפליקציה וב-App Store.</p>
    </div>

    <div class="footer">
        &copy; The Manual.
    </div>

</div>

</body>
</html>
```