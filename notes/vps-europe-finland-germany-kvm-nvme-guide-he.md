# שרתי Linux KVM NVMe באירופה (פינלנד וגרמניה): מיקומים, מחירים ואמצעי תשלום

כאשר מפתחים או צוותי תפעול בישראל בוחנים שכירת שרת Linux KVM באירופה, שתי שאלות מעשיות עולות לפני ההזמנה: האם זמני התגובה מישראל למרכז הנתונים מתאימים לאופי השירות, והאם ניתן לשלם על ההזמנה הראשונה ישירות בלי לטעון יתרה מראש בחשבון. מדריך זה מרכז את המיקומים הפיזיים של MOTSELL, המחירון הציבורי בדולר אמריקאי, אפשרויות התשלום ותנאי הניהול העצמי.

## אין מרכז נתונים בישראל או במזרח התיכון, הפריסה בפינלנד ובגרמניה בלבד

MOTSELL מפעילה שרתים אך ורק בשלושה אתרי Hetzner באירופה: נירנברג (`nbg1`) ופלקנשטיין (`fsn1`) בגרמניה, והלסינקי (`hel1`) בפינלנד. אין ל-MOTSELL שרתים בישראל (תל אביב, פתח תקווה או חיפה) ואין מרכזי נתונים במזרח התיכון.

התעבורה מישראל לאירופה עוברת דרך כבלים תת-ימיים בינלאומיים, ולכן זמני ההלוך-חזור (round-trip latency) גבוהים יותר מאירוח מקומי בתוך ישראל, והניתוב תלוי בספק האינטרנט ובאזור באירופה (מיקום בגרמניה קרוב יותר גאוגרפית מפינלנד). תשתית זו מתאימה לבוטים של Telegram שפועלים ברציפות, תהליכי Python ברקע, משימות מתוזמנות, שירותי Docker Compose המתחברים לממשקים באירופה או יישומים לקהל אירופי. עבור מערכות הדורשות זמן תגובה מקומי נמוך מאוד מתחת ל-30 אלפיות שנייה למשתמשי קצה בישראל, צמתים באירופה אינם מתאימים. ניתן לבדוק את המסלול מהחיבור הנוכחי בדפדפן לפני ההזמנה:

- [בדיקת מסלול לפינלנד (`hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave32_20261231&utm_content=he_kvm_nvme#route-check)
- [בדיקת מסלול לגרמניה (`nbg1` ו-`fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave32_20261231&utm_content=he_kvm_nvme#route-check)

כלי הדפדפן פונה לשרתי בדיקה ציבוריים בכל אזור Hetzner (`hel1`, `nbg1`, `fsn1`). התוצאה משקפת את הנתיב הכללי מספק האינטרנט שלך, ואינה מהווה התחייבות למספר מילישניות מדויק על השרת הפיזי הספציפי שיוקצה לאחר התשלום. הרשימה המלאה של המיקומים זמינה בעמוד [motsell.com/en/locations](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave32_20261231&utm_content=he_kvm_nvme).

## מפרט KVM NVMe ומחירון ציבורי בדולר

שלוש החבילות מבוססות על וירטואליזציית Linux KVM מעל אחסון NVMe SSD, עם ליבות vCPU משותפות וחיבור רשת של 10 Gbit/s משותף ללא התחייבות לרוחב פס מינימלי. אלו שרתים מבוססי CPU בלבד ללא מאיצים גרפיים (GPU), עם הקצאת כתובות IPv4 ו-IPv6 בהתאם לטווחים הזמינים באזור. מחירי הדולר הרשומים ב-[קטלוג הציבורי](https://motsell.com/catalog.json) תקפים לתקופות של 1, 3, 6 ו-12 חודשים:

| חבילה | vCPU | זיכרון RAM | אחסון NVMe SSD | חודש 1 | 3 חודשים | 6 חודשים | 12 חודשים |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VPS 2 CPU / 4 GB RAM | 2 | 4 GB | 40 GB | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 | 8 GB | 80 GB | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 | 16 GB | 160 GB | $32.90 | $98.70 | $197.40 | $394.80 |

חבילת 2 CPU, 4 GB RAM ו-40 GB NVMe מספיקה למערך Docker Compose קטן עם PostgreSQL, יישומי Django או FastAPI, בוט Telegram ושרת משחק פרטי של Minecraft Java. חבילת 4 CPU, 8 GB RAM ו-80 GB NVMe מוסיפה מקום לגיבויים מקומיים של בסיסי נתונים, מטמון בנייה והרצת מכולות במקביל. חבילת 8 CPU, 16 GB RAM ו-160 GB NVMe מיועדת לבסיסי נתונים גדולים יותר או לעומסי עיבוד מקבילים.

## הזמנה ראשונה ללא הפקדה מוקדמת ו-16 אמצעי תשלום ב-Digiseller

בנתוני הקטלוג הנוכחיים הערך `requiresMotsellBalanceBeforeFirstOrder` מוגדר כ-`false`, כך שאין צורך לטעון כסף לחשבון MOTSELL לפני ההזמנה הראשונה. הסליקה מתבצעת ישירות דרך Digiseller (`id_d=2988381`), המציג כעת 16 אמצעי תשלום פעילים:

- כרטיסים וערוצי תשלום אזוריים: כרטיס בנק (`Card` דרך `BNK` ו-`CL1`), `Alipay` (`PSN`), `PIX` (`PSC`), `PhonePe (UPI)` (`FPY`), `SberPay` (`SMS`), `Faster Payments System` (`ATM`), `Gift Card` (`GCT`)
- מטבעות קריפטו וארנקים דיגיטליים: `Binance Pay` (`CCR`), `USDT` (`TRC`), `Bitcoin` (`BTC`), `Litecoin` (`LTC`), `Ethereum` (`GMH`), `WebMoney` (`WMT`), `PAYMER` (`PPZ`), `Digiseller` (`PRZ`)

הזמינות המדויקת עבור ישראל, המרת המטבע והסכום הסופי לתשלום מוצגים במסך הקופה לפני האישור. מסמך זה אינו מניח שערי חליפין או עמלות מראש; יש לוודא את הסכום הסופי ישירות במסך התשלום.

## תור הקצאה ואחריות לניהול עצמי

לפני ביצוע הרכישה חשוב להכיר שני כללי תפעול המופיעים ב-[סקירת ה-VPS](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave32_20261231&utm_content=he_kvm_nvme) וב-[שאלות נפוצות](https://motsell.com/en/faq?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave32_20261231&utm_content=he_kvm_nvme):

1. השרת ניתן בניהול עצמי מלא (self-managed): תחזוקת מערכת ההפעלה, עדכוני אבטחה, חומת אש, רשומות DNS, תעודות TLS וגיבויים הם באחריות המשתמש בלבד.
2. כאשר הקיבולת בעיר שנבחרה מלאה זמנית, ההזמנה נכנסת לתור הקצאה, ותקופת השכירות המשולמת מתחילה להימנות רק מרגע מסירת השרת בפועל.

## בדיקות מקדימות ל-Docker Compose, Python ו-Minecraft לפני העברה

כדי לשמור על תקציב הדיסק של 40 GB או 80 GB ולצמצם תקלות בעת מעבר לשרת חדש:

- הכלי `@motsell/compose-check@0.2.1` (מצריך Node.js >= 22, ללא תלויות חיצוניות, ב-[מאגר GitHub](https://github.com/motsell/compose-check)) מאפשר השוואה מקומית בין שני קובצי Compose לפני הפעלה. הכלי מחזיר קוד יציאה `1` רק כאשר מזוהים שינויים מסוג `'important'` (`VOLUME_PHYSICAL_NAME_CHANGED`, `NETWORK_PHYSICAL_NAME_CHANGED`, `MOUNT_MISSING`, `SERVICE_MISSING`), קוד `0` עבור התראות `'review'` (`IMAGE_CHANGED`, `PORTS_CHANGED`), וקוד `2` בשגיאת קלט; הוא אינו בודק מדיניות `restart` ואינו סורק פגיעויות אבטחה. חישוב נפח אחסון מפורט בעמוד [Docker VPS](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave32_20261231&utm_content=he_kvm_nvme#migration-disk-fit), ברשימה [Django VPS disk budget](https://github.com/motsell/motsell/blob/main/notes/django-vps-disk-budget.md) ובכלי הדפדפן [Compose Check](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave32_20261231&utm_content=he_kvm_nvme).
- ליישומי Python ולבוטים של Telegram קיימים מדריכים ייעודיים ב-[Python VPS](https://motsell.com/en/vps-python?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave32_20261231&utm_content=he_kvm_nvme#order) וב-[Telegram Bot Migration](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave32_20261231&utm_content=he_kvm_nvme).
- מפרטים עבור שרתי משחק Java באירופה מוצגים בעמוד [Minecraft VPS](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave32_20261231&utm_content=he_kvm_nvme#order). זהו שירות VPS עצמאי המסופק על ידי MOTSELL, אינו שירות Minecraft רשמי ואינו מאושר על ידי Mojang או Microsoft או קשור אליהן.

לשאלות על קיבולת זמינה או על הזמנה הממתינה בתור ניתן לפנות ל-[support@motsell.com](mailto:support@motsell.com); אין לכלול בפנייה סיסמאות, אסימוני גישה או מפתחות פרטיים.
