# Clinic Management App — Requirements: Scheduling & Billing
# מערכת ניהול קליניקה — דרישות: תזמון וחיוב

**Version / גרסה:** 0.2 (draft / טיוטה) · **Date / תאריך:** 2026-11-28 · **Owner / בעלים:** Gil

**Status:** Elicited requirements for scheduling and billing. Patient records, messaging and non-functional requirements still need elicitation.
**סטטוס:** דרישות שנאספו לתזמון ולחיוב. רשומות מטופלים, הודעות ודרישות לא-פונקציונליות טרם נאספו.

---

## 1. Context / הקשר

- Single-practitioner mental-health practice, owned and operated by the therapist (the only system user).
- קליניקה פרטית לטיפול נפשי של מטפל יחיד, שהוא גם המשתמש היחיד במערכת.
- Two client types: **Therapy (טיפול)** and **Supervision (הדרכה)**. Both are one-on-one.
- שני סוגי לקוחות: **טיפול** ו**הדרכה**, שניהם פרטניים.
- Clients have no self-service. Only the therapist schedules, moves and cancels.
- אין ללקוחות שירות עצמי. רק המטפל קובע, מזיז ומבטל.
- Business status: עוסק מורשה. Invoicing is done in Green Invoice (Morning).
- מעמד עסקי: עוסק מורשה. החשבוניות מופקות בחשבונית ירוקה (Morning).

## 2. Glossary / מילון מונחים

| Term | מונח | Definition / הגדרה |
|---|---|---|
| Client | לקוח | A therapy client or a supervisee. / מטופל או מודרך. |
| Recurring slot | משבצת קבועה | A weekly fixed time owned by a client: weekday, time, session type, mode, start date, end condition. / זמן שבועי קבוע השייך ללקוח. |
| Session | פגישה | One dated occurrence, either generated from a slot or added ad hoc. / מופע מתוארך יחיד, ממשבצת או חד-פעמי. |
| Session type | סוג פגישה | Single (פגישה) or Double (פגישה כפולה). |
| Mode | אופן | Physical (פרונטלי) or Virtual (מקוון). |
| Block | חסימה | Hours or dates where new sessions require confirmation after a warning. / שעות או תאריכים שבהם קביעת פגישה דורשת אישור אחרי אזהרה. |
| Availability pattern | תבנית זמינות | The therapist's weekly working hours, with date-ranged overrides. / שעות העבודה השבועיות, עם חריגות לטווחי תאריכים. |
| Cancellation policy | מדיניות ביטול | An ordered list of (minimum notice → charge %) tiers. / רשימה מסודרת של מדרגות (הודעה מוקדמת מינימלית → אחוז חיוב). |
| Review date | תאריך בדיקה | An optional date on a slot. Sessions after it trigger a warning. / תאריך אופציונלי במשבצת; פגישות אחריו מעוררות אזהרה. |
| Horizon | אופק | How far ahead recurring sessions are shown. / עד כמה קדימה מוצגות פגישות קבועות. |
| Balance | יתרה | The sum of unpaid chargeable items for a client. / סכום הפריטים לחיוב שטרם שולמו. |

## 3. Configuration hierarchy / היררכיית הגדרות

**CFG-1** The system shall resolve configurable settings at three levels: Global → Client type → Client. The most specific defined value applies.
המערכת תקבע ערכי הגדרות בשלוש רמות: כללי ← סוג לקוח ← לקוח. הערך הספציפי ביותר שהוגדר הוא הקובע.

**CFG-2** CFG-1 shall apply at least to: cancellation policy, move-charge policy, session prices, reminder settings, and reminder template.
CFG-1 יחול לפחות על: מדיניות ביטול, מדיניות חיוב בהזזה, מחירי פגישות, הגדרות תזכורת ותבנית תזכורת.

**CFG-3** Single-session length, double-session length, minimum break and calendar horizon shall be global settings.
אורך פגישה, אורך פגישה כפולה, הפסקה מינימלית ואופק היומן יהיו הגדרות כלליות.

## 4. Recurring slots & sessions / משבצות קבועות ופגישות

**SCH-1** The therapist shall be able to create, move and delete recurring weekly slots for a client. A client may have any number of slots.
המטפל יוכל ליצור, להזיז ולמחוק משבצות שבועיות קבועות ללקוח. ללקוח יכולות להיות משבצות במספר בלתי מוגבל.

**SCH-2** Changes to a slot shall support an effective date ("from date X onward"). Sessions before that date remain unchanged.
שינויים במשבצת יתמכו בתאריך תחולה ("מתאריך X והלאה"). פגישות שלפני התאריך לא ישתנו.

**SCH-3** A slot's end condition shall be one of: indefinite, end date, or number of sessions.
תנאי הסיום של משבצת יהיה אחד מאלה: ללא הגבלה, תאריך סיום או מספר פגישות.

**SCH-4** A slot may have an optional review date, independent of its end condition. Generating or creating a session dated after the review date shall trigger a warning, and the therapist may confirm, extend the review date, or stop.
למשבצת יכול להיות תאריך בדיקה אופציונלי, בנפרד מתנאי הסיום. יצירת פגישה שתאריכה אחרי תאריך הבדיקה תעורר אזהרה, והמטפל יוכל לאשר, להאריך את תאריך הבדיקה או לעצור.

**SCH-5** The calendar shall display recurring sessions up to the global horizon (CFG-3).
היומן יציג פגישות קבועות עד האופק הכללי (CFG-3).

**SCH-6** The therapist shall be able to add, move and cancel one or more sessions in a single action, including ad-hoc sessions outside any slot.
המטפל יוכל להוסיף, להזיז ולבטל פגישה אחת או יותר בפעולה אחת, כולל פגישות חד-פעמיות שאינן שייכות למשבצת.

**SCH-7** Each slot and session shall have a session type (Single or Double) and a mode (Physical or Virtual).
לכל משבצת ופגישה יהיו סוג פגישה (רגילה או כפולה) ואופן (פרונטלי או מקוון).

**SCH-8** Virtual slots and sessions shall carry a free-text field describing how the session is held (platform, link, phone).
למשבצות ולפגישות מקוונות יהיה שדה טקסט חופשי המתאר כיצד הפגישה מתקיימת (פלטפורמה, קישור, טלפון).

**SCH-9** Each session shall carry three manually set status marks: *Verified with client*, *Paid*, and *Invoice/receipt issued*.
לכל פגישה יהיו שלושה סימוני סטטוס ידניים: *אומת מול הלקוח*, *שולם*, *הופקה חשבונית/קבלה*.

## 5. Cancellation & deletion / ביטול ומחיקה

**CAN-1** Cancelling a session shall keep the session on record as cancelled. The client's slot is unaffected.
ביטול פגישה ישאיר אותה ברישום כמבוטלת. המשבצת של הלקוח לא תיפגע.

**CAN-2** Deleting a slot shall release the time. The client no longer owns it.
מחיקת משבצת תשחרר את הזמן, והוא כבר לא שייך ללקוח.

**CAN-3** A cancelled session's time shall be available for booking another client.
הזמן של פגישה שבוטלה יהיה פנוי לקביעה ללקוח אחר.

**CAN-4** Every cancellation shall record who cancelled (therapist or client) and the cancellation timestamp. The system shall always ask who cancelled.
כל ביטול יתעד מי ביטל (מטפל או לקוח) ואת מועד הביטול. המערכת תשאל תמיד מי ביטל.

**CAN-5** A cancellation by the therapist shall be non-chargeable.
ביטול על ידי המטפל לא יחויב.

**CAN-6** For a cancellation by the client, the system shall apply the client's cancellation policy (CFG-1) to the notice period (session start minus cancellation timestamp) and suggest a charge. The therapist shall confirm or override the suggestion every time.
בביטול על ידי הלקוח, המערכת תחיל את מדיניות הביטול של הלקוח (CFG-1) על תקופת ההודעה המוקדמת (מועד הפגישה פחות מועד הביטול) ותציע חיוב. המטפל יאשר או ישנה את ההצעה בכל פעם.

**CAN-7** A cancellation policy shall be an ordered list of (minimum notice → charge %) tiers. A single threshold is a one-tier list.
מדיניות ביטול תהיה רשימה מסודרת של מדרגות (הודעה מוקדמת מינימלית ← אחוז חיוב). סף יחיד הוא רשימה בת מדרגה אחת.

**CAN-8** There shall be a setting, off by default, that displays the client's cancellation history (count and rate) when the charge decision is made.
תהיה הגדרה, כבויה כברירת מחדל, שתציג את היסטוריית הביטולים של הלקוח (מספר ושיעור) בעת החלטה על חיוב.

**CAN-10** *No-show* shall be a separate session status. Its default charge suggestion shall equal a client cancellation with zero notice. The default is configurable (CFG-1), and the therapist confirms or overrides it.
*אי-הגעה* תהיה סטטוס פגישה נפרד. הצעת החיוב שלה כברירת מחדל תהיה כמו ביטול של לקוח ללא הודעה מוקדמת. ברירת המחדל ניתנת להגדרה (CFG-1), והמטפל מאשר או משנה.

**CAN-9** Whether a client-requested move is charged shall be configurable (CFG-1). The current global default is free. Where charging applies, the cancellation policy logic (CAN-6) shall be used.
חיוב על הזזה לבקשת הלקוח יהיה ניתן להגדרה (CFG-1). ברירת המחדל הכללית הנוכחית היא ללא חיוב. כאשר יש חיוב, יחול מנגנון מדיניות הביטול (CAN-6).

## 6. Conflicts / התנגשויות

**CON-1** When a session is created or moved so that it overlaps another session or event, the system shall warn and ask whether to cancel the existing one.
כאשר נוצרת או מוזזת פגישה כך שהיא חופפת לפגישה או לאירוע אחר, המערכת תזהיר ותשאל אם לבטל את הקיים.

**CON-2** If the therapist chooses to cancel, the existing session shall be recorded as cancelled under CAN-4 (the system asks who cancelled).
אם המטפל בוחר לבטל, הפגישה הקיימת תתועד כמבוטלת לפי CAN-4 (המערכת תשאל מי ביטל).

**CON-3** If the therapist chooses not to cancel, the system shall ask whether to abort the new booking or to double-book.
אם המטפל בוחר שלא לבטל, המערכת תשאל אם לבטל את הקביעה החדשה או לקבוע פגישה כפולה בחפיפה.

**CON-4** If the gap between consecutive sessions is shorter than the minimum break (CFG-3), the system shall show a strong warning and require confirmation.
אם הרווח בין פגישות עוקבות קצר מההפסקה המינימלית (CFG-3), המערכת תציג אזהרה בולטת ותדרוש אישור.

## 7. Availability, blocks & holidays / זמינות, חסימות וחגים

**AVL-1** The therapist shall define a weekly availability pattern of working hours per weekday.
המטפל יגדיר תבנית זמינות שבועית של שעות עבודה לכל יום בשבוע.

**AVL-2** The therapist shall be able to define date-ranged overrides (from–to) to the pattern, for example "1 May–10 Sep: Fridays off". When a range ends, the base pattern applies again. Ranges do not repeat automatically.
המטפל יוכל להגדיר חריגות לטווחי תאריכים (מ–עד), למשל "1 במאי–10 בספטמבר: ימי שישי חופשיים". בסיום הטווח חוזרת התבנית הבסיסית. הטווחים אינם חוזרים אוטומטית.

**AVL-3** A new override may be pre-filled by copying a past range, then edited.
ניתן ליצור חריגה חדשה על ידי העתקת טווח קודם ועריכתו.

**AVL-4** The system shall provide a report of past availability patterns and ranges.
המערכת תספק דוח של תבניות זמינות וטווחים קודמים.

**AVL-5** Booking outside the availability pattern shall trigger a warning and require confirmation.
קביעה מחוץ לתבנית הזמינות תעורר אזהרה ותדרוש אישור.

**BLK-1** The therapist shall be able to block hours and dates. Creating a session in blocked time shall trigger a warning and require confirmation.
המטפל יוכל לחסום שעות ותאריכים. יצירת פגישה בזמן חסום תעורר אזהרה ותדרוש אישור.

**BLK-2** When a block covers existing sessions, the therapist shall choose whether those sessions stay or are marked cancelled.
כאשר חסימה חלה על פגישות קיימות, המטפל יבחר אם הן יישארו או יסומנו כמבוטלות.

**HOL-1** The system shall include Israeli and Jewish holidays, including erev chag (a full day or from a configurable hour).
המערכת תכלול את חגי ישראל והחגים היהודיים, כולל ערבי חג (יום מלא או משעה הניתנת להגדרה).

**HOL-2** The therapist shall be able to add custom holiday dates.
המטפל יוכל להוסיף תאריכי חג מותאמים אישית.

**HOL-3** Each holiday shall have a behavior: **Block** (as BLK-1/BLK-2) or **Verify** (sessions remain, flagged *pending verification*). A global default behavior applies, and it can be overridden per holiday.
לכל חג תהיה התנהגות: **חסימה** (כמו BLK-1/BLK-2) או **אימות** (הפגישות נשארות ומסומנות *ממתין לאימות*). חלה התנהגות ברירת מחדל כללית, וניתן לשנות אותה לכל חג.

**HOL-4** A cancellation of a session on a Verify date shall be suggested as no charge, whatever the client's policy.
ביטול פגישה בתאריך אימות יוצע ללא חיוב, ללא קשר למדיניות הלקוח.

## 8. Waitlist / רשימת המתנה

**WL-1** The system shall maintain a waitlist. Each entry holds the client, preferred days and hours, one-time or recurring, session type, and mode.
המערכת תנהל רשימת המתנה. כל רשומה כוללת לקוח, ימים ושעות מועדפים, חד-פעמי או קבוע, סוג פגישה ואופן.

**WL-2** When time is freed (a cancelled session or a deleted slot), the system shall suggest matching waitlist entries, ordered by therapist-set priority first and waiting time second.
כאשר מתפנה זמן (פגישה שבוטלה או משבצת שנמחקה), המערכת תציע רשומות מתאימות מרשימת ההמתנה, לפי עדיפות שקבע המטפל ולאחר מכן לפי זמן ההמתנה.

## 9. Non-client events / אירועים שאינם לקוחות

**EVT-1** The therapist shall be able to add personal professional events (for example, own therapy or supervision). They have the same behavior as client slots and sessions: recurrence, effective-dated changes, cancellation recording, and conflict warnings.
המטפל יוכל להוסיף אירועים מקצועיים אישיים (למשל טיפול או הדרכה שלו). התנהגותם זהה למשבצות ולפגישות של לקוחות: חזרתיות, שינויים מתאריך תחולה, תיעוד ביטולים ואזהרות התנגשות.

**EVT-2** Each event may carry a minimal expense record: amount, paid or unpaid, and payment date.
לכל אירוע יכולה להיות רשומת הוצאה מינימלית: סכום, שולם או לא, ותאריך תשלום.

## 10. Reminders & calendar sync / תזכורות וסנכרון יומן

**REM-1** Session reminders shall be off by default and enabled per client by the therapist.
תזכורות לפגישות יהיו כבויות כברירת מחדל, והמטפל יפעיל אותן לכל לקוח בנפרד.

**REM-2** Per client, the therapist shall set the channel (SMS, WhatsApp, email) and the lead time (default 24 hours).
המטפל יקבע לכל לקוח את הערוץ (SMS, וואטסאפ, דוא"ל) ואת זמן ההקדמה (ברירת מחדל: 24 שעות).

**REM-3** The default reminder template shall be neutral, with no therapy-related wording. It shall include virtual-session details when relevant, and the therapist can edit it globally and per client.
תבנית התזכורת תהיה ניטרלית כברירת מחדל, ללא ניסוח הקשור לטיפול. היא תכלול את פרטי הפגישה המקוונת כשרלוונטי, והמטפל יוכל לערוך אותה ברמה הכללית ולכל לקוח.

**SYN-1** The system shall sync sessions one way to the therapist's personal calendar, as busy events labelled with the client's initials. There is no inbound sync.
המערכת תסנכרן פגישות בכיוון אחד ליומן האישי של המטפל, כאירועים תפוסים המסומנים בראשי התיבות של הלקוח. אין סנכרון בכיוון ההפוך.

## 11. Billing / חיוב

**BIL-1** Session prices shall be set per session type (single or double) at the CFG-1 levels. Price changes shall be effective-dated, and past sessions keep the price they had.
מחירי הפגישות ייקבעו לכל סוג פגישה (רגילה או כפולה) ברמות CFG-1. שינויי מחיר יחולו מתאריך תחולה, ופגישות קודמות ישמרו על מחירן.

**BIL-2** Prices are final and VAT-inclusive. A VAT rate change shall not change the client price. The VAT breakdown is computed at invoicing.
המחירים סופיים וכוללים מע"מ. שינוי בשיעור המע"מ לא ישנה את המחיר ללקוח. פירוט המע"מ מחושב בעת הפקת החשבונית.

**BIL-3** The payment mode shall be set per client: per session, or aggregated (one payment or invoice covers several sessions).
אופן התשלום ייקבע לכל לקוח: לפי פגישה, או מצטבר (תשלום או חשבונית אחת לכמה פגישות).

**BIL-4** A "Calculate balance" action shall compute the client's balance from unpaid chargeable items: held sessions and charged cancellations.
פעולת "חישוב יתרה" תחשב את יתרת הלקוח מתוך הפריטים לחיוב שטרם שולמו: פגישות שהתקיימו וביטולים שחויבו.

**BIL-5 (critical / קריטי)** The balance shall always be itemised (date, type, amount, and the reason for any charged cancellation). It shall never be shown as a bare total.
היתרה תוצג תמיד בפירוט (תאריך, סוג, סכום וסיבת החיוב בביטול). לעולם לא תוצג כסכום בלבד.

**BIL-6 (critical / קריטי)** Before calculating, the system shall warn about unresolved items (a client cancellation without a charge decision, or an unverified session) and exclude them from the total until they are resolved.
לפני החישוב, המערכת תזהיר על פריטים לא פתורים (ביטול של לקוח ללא החלטת חיוב, או פגישה שלא אומתה) ותוציא אותם מהסכום עד שייפתרו.

**BIL-4a** The balance calculation shall use a cut-off date. A global default applies, and it can be changed for each run.
חישוב היתרה יתבסס על תאריך חיתוך. חלה ברירת מחדל כללית, וניתן לשנות אותה בכל הרצה.

**BIL-7** Recording a payment shall mark sessions paid from the oldest unpaid session forward.
רישום תשלום יסמן פגישות כשולמו החל מהפגישה הוותיקה ביותר שלא שולמה והלאה.

**BIL-8** When a payment does not exactly cover whole sessions, the system shall ask each time whether to record a partially paid session or a credit carried forward.
כאשר תשלום אינו מכסה פגישות שלמות בדיוק, המערכת תשאל בכל פעם אם לרשום פגישה ששולמה חלקית או זיכוי שיועבר הלאה.

**BIL-9** Each payment shall record its amount, date and method (cash, bank transfer, Bit/PayBox, check, credit card).
כל תשלום יתעד סכום, תאריך ואמצעי תשלום (מזומן, העברה בנקאית, ביט/פייבוקס, צ'ק, כרטיס אשראי).

**BIL-10 (critical / קריטי)** All payment and paid-status changes shall be logged with a timestamp and be traceable.
כל שינוי בתשלום או בסטטוס תשלום יתועד עם חותמת זמן וניתן יהיה להתחקות אחריו.

**BIL-11** The system shall provide income reports by payment method and by period.
המערכת תספק דוחות הכנסה לפי אמצעי תשלום ולפי תקופה.

**INV-1** The baseline is manual invoicing: the therapist issues documents in Green Invoice and marks sessions *Invoiced* in the app, with an optional document number.
בסיס המערכת הוא הפקה ידנית: המטפל מפיק מסמכים בחשבונית ירוקה ומסמן במערכת שהפגישות *חויבו בחשבונית*, עם מספר מסמך אופציונלי.

**INV-2 (optional / אופציונלי)** Green Invoice API integration: create the document from selected sessions with one action and store the document number. Prerequisite: a Morning plan with API access (Best or higher).
אינטגרציה עם ה-API של חשבונית ירוקה: הפקת מסמך מפגישות נבחרות בפעולה אחת ושמירת מספר המסמך. תנאי מקדים: מנוי Morning עם גישת API (Best ומעלה).

**INS-1** The billed party shall be set per client: the client, or the insurer.
הגורם המחויב ייקבע לכל לקוח: הלקוח או חברת הביטוח.

**INS-2** The system shall track insurance claims: the sessions included, the amount, dates, and status (submitted → approved or rejected → paid).
המערכת תעקוב אחר תביעות ביטוח: הפגישות הכלולות, הסכום, התאריכים והסטטוס (הוגשה ← אושרה/נדחתה ← שולמה).

**INS-3** Who pays a charged cancellation for an insurance client shall be decided per client.
מי משלם על ביטול שחויב אצל לקוח מבוטח ייקבע לכל לקוח.

**INS-4** For a rejected or partially paid claim, the system shall suggest one of three actions for the uncovered amount: move it to the client's balance (on approval), resubmit, or write it off. Nothing reaches the client's balance without confirmation.
בתביעה שנדחתה או שולמה חלקית, המערכת תציע אחת משלוש פעולות לסכום שלא כוסה: העברה ליתרת הלקוח (באישור), הגשה מחדש או מחיקה. שום סכום לא יעבור ליתרת הלקוח בלי אישור.

## 12. Action-items report / דוח משימות לביצוע

**ACT-1** The system shall generate an action-items report covering:
(1) sessions affected by a block or holiday that need client contact or verification;
(2) client cancellations and no-shows awaiting a charge decision;
(3) slots whose review date is near or has passed;
(4) clients with an open balance to communicate;
(5) insurance claims that are pending or rejected and need action;
(6) waitlist matches for freed time;
(7) sessions not yet invoiced, for clients who are invoiced.
המערכת תפיק דוח משימות לביצוע הכולל:
(1) פגישות שהושפעו מחסימה או מחג ודורשות פנייה ללקוח או אימות;
(2) ביטולים של לקוחות ואי-הגעות הממתינים להחלטת חיוב;
(3) משבצות שתאריך הבדיקה שלהן קרוב או עבר;
(4) לקוחות עם יתרה פתוחה שיש לעדכן אותם;
(5) תביעות ביטוח ממתינות או שנדחו ודורשות טיפול;
(6) התאמות מרשימת ההמתנה לזמן שהתפנה;
(7) פגישות שטרם הופקה עבורן חשבונית, ללקוחות שמקבלים חשבונית.

**ACT-2** An item shall clear when its underlying condition is resolved (for example, when the session is marked *Verified with client*).
פריט ייסגר כאשר התנאי שיצר אותו נפתר (למשל, כשהפגישה מסומנת *אומת מול הלקוח*).

**ACT-3** The report shall always be available on demand. The home-screen summary and the daily notification shall each be a global setting, off by default.
הדוח יהיה זמין תמיד לפי דרישה. סיכום במסך הבית והתראה יומית יהיו כל אחד הגדרה כללית, כבויה כברירת מחדל.

## 13. Records (partial) / רשומות (חלקי)

**REC-1** Each session may have an optional free-text note.
לכל פגישה יכולה להיות הערה אופציונלית בטקסט חופשי.

**REC-2** Each session may have optional attached documents.
לכל פגישה יכולים להיות מסמכים מצורפים אופציונליים.

## 14. Initial non-functional notes / הערות ראשוניות לדרישות לא-פונקציונליות

- **NFR-0** The data is mental-health data, the most sensitive category. The system falls under Israel's Privacy Protection Law (including Amendment 13) and the Data Security Regulations, and records are subject to patient-rights obligations (access, retention). The detailed requirements will be elicited together with the records module, after checking the current regulations.
- המידע הוא מידע בריאות נפש, הרגיש ביותר. המערכת כפופה לחוק הגנת הפרטיות (כולל תיקון 13) ולתקנות אבטחת מידע, והרשומות כפופות לחובות מתחום זכויות המטופל (עיון, שמירה). הדרישות המפורטות ייאספו יחד עם מודול הרשומות, לאחר בדיקת הרגולציה העדכנית.
- Syncing client initials to an external calendar (SYN-1) is a conscious decision to place personal data outside the system.
- סנכרון ראשי תיבות של לקוחות ליומן חיצוני (SYN-1) הוא החלטה מודעת להוציא מידע אישי מחוץ למערכת.
- WhatsApp reminders need the WhatsApp Business API (pre-approved templates, per-message cost).
- תזכורות בוואטסאפ דורשות את WhatsApp Business API (תבניות מאושרות מראש, עלות לכל הודעה).

## 15. Open items / נושאים פתוחים

1. Rest of the records module: client-level data, טיפול vs הדרכה differences, access, retention. / המשך מודול הרשומות: נתונים ברמת הלקוח, הבדלים בין טיפול להדרכה, גישה, שמירה.
2. Messaging beyond reminders (forms, sending receipts). / הודעות מעבר לתזכורות (טפסים, שליחת קבלות).
3. Platform and hosting: devices, offline use, cloud or local, backups. / פלטפורמה ואירוח: מכשירים, עבודה ללא רשת, ענן או מקומי, גיבויים.
4. Full session status lifecycle (scheduled, held, cancelled, no-show) as a state machine. / מחזור חיים מלא של סטטוס פגישה (מתוכננת, התקיימה, בוטלה, אי-הגעה) כמכונת מצבים.

Confirmed on 2026-11-28: waitlist ordering is priority, then waiting time; holiday override (HOL-3) is per holiday. / אושר ב-2026-11-28: סדר רשימת ההמתנה הוא עדיפות ואחריה זמן המתנה; חריגת החג (HOL-3) היא לכל חג.
