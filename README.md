English
---

# Sudoku

A smart and calm Sudoku Progressive Web App (PWA) that runs completely in the browser with no internet connection required, supporting Arabic and English as well as light and dark themes.

**Play live:** https://aiye777.github.io/calm-sudoku/
<p align="center">
  <img src="./preview-home.png" alt="Sudoku home screen" width="240" />
  &nbsp;&nbsp;
  <img src="./preview-game.png" alt="Sudoku game screen" width="240" />
</p>


## Key Features

- **Two Game Modes:**
  - **Calm:** No timer and no game over, designed for focus and relaxation.
  - **Challenge:** Timer enabled, up to **5 mistakes**, **3 hints**, and a pause option.
- **Three Difficulty Levels (with unique-solution verification):**
  - **Easy:** 43 clues (solvable using singles only).
  - **Medium:** 34 clues.
  - **Hard:** 27 clues.
- **Two Error-Checking Modes (in Settings):**
  - **Rules only (default):** Highlights only duplicate digits in the same row, column, or 3x3 box in red, with a **Check** button that compares entered digits against the final solution and briefly highlights mismatches in amber.
  - **Preset solution:** Instant comparison against the preset solution on every entry.
- **Helpful Tools:** Undo, Redo, Erase, Notes (automatically clears related notes when a valid digit is placed), and Hints with logical explanations.
- **Flexible Interface:** Arabic (`RTL`) and English (`LTR`), light and dark themes, win statistics per difficulty, and responsive layout for phones and desktops.
- **Offline Support & Installable PWA:** Includes an in-settings install prompt when supported by the browser. Uses `network-first` for HTML pages so updates arrive automatically while online (falling back to cache offline), and `cache-first` for static assets (cache version `sudoku-aiye777-v4`).

## Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `1` – `9` | Enter a digit |
| `Backspace` / `Delete` | Erase the selected cell |
| `N` | Toggle Notes mode |
| `Ctrl` / `Cmd` + `Z` | Undo |
| `Ctrl` / `Cmd` + `Y` | Redo |
| Arrow keys | Move between cells |

## Privacy & Local Storage

The game runs 100% locally with no external servers or tracking. Your saved game, preferences, and win statistics are stored only in your browser's `localStorage`, and you can delete the saved game or reset all data anytime from Settings.

## Project Structure

- `index.html`: Interface, styling, puzzle generator/solver, and game logic.
- `manifest.json`: Progressive Web App configuration.
- `sw.js`: Service Worker for caching and offline support.
- `icon-192.png` / `icon-512.png`: App icons.
- `README.md`: Project documentation.
- `LICENSE`: License information (MIT License).

## License & Copyright

© 2026 [aiye777](https://github.com/aiye777) — Released under the [MIT License](./LICENSE). You are free to use, copy, modify, and share this project as long as you keep the original copyright and license notice. Sudoku rules themselves are public domain; this UI and generator were built independently.

## Acknowledgments

Developed with assistance from **Google Gemini** (`Gemini Helium`).

---

Arabic
---

<div dir="rtl">

# سودوكو

لعبة سودوكو بصيغة تطبيق ويب تقدمي (PWA)، تعمل بالكامل داخل المتصفح ودون الحاجة إلى إنترنت، وتدعم اللغتين العربية والإنجليزية والوضعين الفاتح والداكن.

**العب مباشرةً:** https://aiye777.github.io/calm-sudoku/
<p align="center">
  <img src="./preview-home.png" alt="Sudoku home screen" width="240" />
  &nbsp;&nbsp;
  <img src="./preview-game.png" alt="Sudoku game screen" width="240" />
</p>


## الميزات الرئيسية

- **وضعان للعب:**
  - **هادئ:** دون مؤقت زمني ودون خسارة، للتركيز والاسترخاء.
  - **تحدي:** مؤقت زمني، حد أقصى **5 أخطاء**، **3 تلميحات**، وإمكانية الإيقاف المؤقت.
- **ثلاث درجات صعوبة (مع التحقق من وجود حل وحيد):**
  - **سهل:** 43 رقماً ظاهراً (قابلة للحل بمنطق الخلية الوحيدة).
  - **متوسط:** 34 رقماً ظاهراً.
  - **صعب:** 27 رقماً ظاهراً.
- **نظاما تحقق من الأخطاء (من الإعدادات):**
  - **قواعد فقط (الافتراضي):** ينبّه بالأحمر فقط عند تكرار رقم في الصف أو العمود أو المربع (3×3)، مع زر **فحص** لمقارنة الأرقام المكتوبة بالحل النهائي وتمييز غير المطابق مؤقتاً باللون الأصفر.
  - **بالحل المسبق:** مقارنة فورية مع الحل النهائي عند كل إدخال.
- **أدوات مساعدة:** تراجع، إعادة، مسح، ملاحظات (مع حذف تلقائي للملاحظات المرتبطة بالرقم عند إدخاله دون تعارض أو بشكل صحيح)، وتلميحات تشرح سبب اختيار الرقم.
- **واجهة مرنة:** دعم العربية (من اليمين إلى اليسار) والإنجليزية (من اليسار إلى اليمين)، والوضعين الفاتح والداكن، وإحصائيات الفوز لكل مستوى، وتصميم متجاوب للهواتف والحواسيب.
- **العمل دون إنترنت والتثبيت كتطبيق:** يتضمن خيار تثبيت داخل الإعدادات عند دعم المتصفح. يجلب صفحات HTML من الشبكة أولاً لتصل التحديثات تلقائياً عند توفر الإنترنت (مع العودة إلى النسخة المخزنة عند انقطاعه)، ويقرأ الملفات الثابتة من التخزين المؤقت أولاً (إصدار الكاش `sudoku-aiye777-v4`).

## اختصارات لوحة المفاتيح

| المفتاح | الوظيفة |
| :--- | :--- |
| `1` – `9` | إدخال رقم |
| `Backspace` / `Delete` | مسح الخلية المحددة |
| `N` | تبديل وضع الملاحظات |
| `Ctrl` / `Cmd` + `Z` | تراجع |
| `Ctrl` / `Cmd` + `Y` | إعادة |
| مفاتيح الأسهم | التنقل بين الخلايا |

## الخصوصية والتخزين المحلي

تعمل اللعبة محلياً بالكامل دون خوادم خارجية أو أدوات تتبع. تُحفظ اللعبة الحالية والتفضيلات وإحصائيات الفوز داخل التخزين المحلي للمتصفح (`localStorage`) فقط، ويمكنك حذف اللعبة المحفوظة أو إعادة ضبط جميع البيانات في أي وقت من شاشة الإعدادات.

## بنية المشروع

- `index.html`: الواجهة، والتنسيقات، وخوارزمية توليد الألغاز وحلّها، ومنطق اللعب.
- `manifest.json`: إعدادات تطبيق الويب التقدمي.
- `sw.js`: ملف خدمة العامل المسؤول عن التخزين المؤقت والعمل دون إنترنت.
- `icon-192.png` / `icon-512.png`: أيقونات التطبيق.
- `README.md`: ملف تعريف المشروع وتوثيقه.
- `LICENSE`: معلومات الترخيص (رخصة MIT).

## الترخيص والحقوق

© 2026 [aiye777](https://github.com/aiye777) — المشروع منشور تحت [رخصة MIT](./LICENSE). يمكنك استخدامه ونسخه وتعديله ومشاركته بحرية بشرط الإبقاء على إشعار حقوق النشر والترخيص الأصلي. قواعد لعبة سودوكو نفسها ملكية عامة؛ وقد تم بناء الواجهة والخوارزمية بشكل مستقل.

## شكر وتقدير

تم تطوير هذا المشروع بمساعدة **Google Gemini** (`Gemini Helium`).


</div>
