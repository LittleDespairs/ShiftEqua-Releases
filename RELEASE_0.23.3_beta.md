## Changes

**Minor update · ShiftEqua 0.23.3-beta**

- On a configured desktop, the automatic update prompt now waits for owner or administrator sign-in. If the check fails, it runs again when the connection returns. You confirm installation.
- Sick leave, vacation, days off and no-shows no longer count toward staffing. The shifts stay in the history. Run the generator again to find a replacement or see where coverage is missing.
- A handoff at 15:00 keeps coverage continuous. If the next shift starts at 15:01, the schedule shows a one-minute gap, even when you set the hours manually.
- **Balanced** checks the minimum numbers of women and men on every reassignment. The summary uses the final schedule and explains shortages in the selected language.
- To request or exclude a shift, choose a shift category. Morning is no longer preselected. Days off and vacations need no category.
- At sign-in, select **Forgot password?** and enter your account email. The link is valid for 24 hours. Local accounts require email delivery and a reset link pointing to the same local installation.
- In this build, employee rosters show colleagues’ names without their ID card numbers or personal availability rules. The hosted portal requires a separate server update.

Save your work in every window and back up each local database. In 0.23.2, sign in and go to **Settings → About → Check for updates**. To install manually, close all ShiftEqua windows first. This beta has no Authenticode signature. Before manual installation, check the installer’s SHA-256 against its entry in `SHA256SUMS.txt`.

## Что нового

**Минорное обновление · ShiftEqua 0.23.3-beta**

- В настроенной организации приложение предлагает обновление после входа владельца или администратора. Если проверка не удалась, она повторится при восстановлении связи. Установку подтверждаете вы.
- При больничном, отпуске, выходном или неявке смена остаётся в истории и не засчитывается в покрытие. Запустите генератор повторно, чтобы найти замену или увидеть, где не хватает людей.
- Если один сотрудник заканчивает в 15:00, а другой начинает в 15:00, перерыва нет. При начале в 15:01 расписание покажет минуту без покрытия. Учитывается и время, заданное вручную.
- В режиме **«Баланс»** при каждой замене проверяется минимальное число женщин и мужчин. Сводка строится по итоговому расписанию и объясняет причины дефицита на выбранном языке.
- Чтобы попросить или исключить смену, выберите её категорию. Утро больше не подставляется автоматически. Для выходного и отпуска категория не нужна.
- В окне входа нажмите **«Забыли пароль?»** и укажите email аккаунта. Ссылка действует 24 часа. Для локальной учётной записи нужно настроить отправку писем и указать адрес приложения, которое работает с той же локальной базой.
- В этой версии сотрудники видят имена коллег без номеров удостоверений и персональных правил доступности. Для облачного портала потребуется отдельное обновление сервера.

Сохраните работу во всех окнах и сделайте резервную копию каждой локальной базы. В версии 0.23.2 войдите в приложение и откройте **«Настройки» → «О приложении» → «Проверить обновления»**. Перед ручной установкой закройте все окна ShiftEqua. У этой бета-версии нет подписи Authenticode. Перед ручной установкой сверьте SHA-256 установщика с его строкой в `SHA256SUMS.txt`.

## מה חדש

**עדכון משני · ShiftEqua 0.23.3-beta**

- בארגון שכבר הוגדר, ההצעה לעדכן מופיעה לאחר כניסה של בעלי הארגון או מנהלי המערכת. אם הבדיקה נכשלה, היא תתבצע שוב כשהחיבור יחזור. ההתקנה דורשת את אישורכם.
- במקרה של מחלה, חופשה, יום חופשי או אי־הגעה, המשמרת נשמרת בהיסטוריה ואינה נספרת באיוש. הפעילו שוב את השיבוץ האוטומטי כדי למצוא מחליף או לראות היכן חסרים עובדים.
- אם משמרת אחת מסתיימת ב־15:00 והבאה מתחילה ב־15:00, האיוש רציף. אם הבאה מתחילה ב־15:01, תוצג דקה ללא כיסוי. החישוב כולל גם שעות שהוגדרו ידנית.
- במצב **איזון** נבדק בכל שינוי שיבוץ שמספר הנשים והגברים לא ירד מתחת למינימום הנדרש. הסיכום מבוסס על הסידור הסופי ומסביר את הסיבות למחסור בשפה שנבחרה.
- כדי לבקש משמרת או להימנע ממנה, בחרו את סוג המשמרת. משמרת בוקר כבר לא נבחרת אוטומטית. ליום חופשי או לחופשה אין צורך לבחור סוג משמרת.
- בחלון הכניסה לחצו על **שכחתם את הסיסמה?** והזינו את כתובת האימייל של החשבון. הקישור תקף ל־24 שעות. לחשבון מקומי יש להגדיר שליחת אימייל וכתובת של היישום המחובר לאותו מסד נתונים מקומי.
- בגרסה זו עובדים רואים את שמות עמיתיהם ללא מספרי תעודות זהות או כללי זמינות אישיים. הפורטל בענן דורש עדכון שרת נפרד.

שמרו את השינויים בכל החלונות וגבו כל מסד נתונים מקומי. בגרסה 0.23.2 היכנסו ליישום, פתחו את ״הגדרות״, בחרו ״אודות״ ולחצו על ״בדוק עדכונים״. לפני התקנה ידנית סגרו את כל חלונות ShiftEqua. לגרסת הבטא אין חתימת Authenticode. לפני התקנה ידנית השוו את ערך SHA-256 של קובץ ההתקנה לשורה המתאימה בקובץ `SHA256SUMS.txt`.
