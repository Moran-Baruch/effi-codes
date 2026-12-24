# Crypto lesson website: project notes & handoff

A summary of the work so far, so it can be continued on another computer or in a new session.
Dev discussion is in English or Hebrew; **all site content is in Hebrew, right-to-left**.

## What this is
A one-page website (`index.html`, self-contained, no build step, works offline) that accompanies a lesson on ciphers for 10-year-olds. The teacher projects it on the board; the kids don't touch the computer. Open the file in Chrome. Each topic is a tab. Number keys switch tabs (1 = the first visible tab). A "⛶ מסך מלא" button in the header enters fullscreen for projecting.

## Tabs (core, always visible)
| # | Tab | What it does |
|---|-----|--------------|
| 0 | 🏁 פתיחה (opening) | Default tab. Three emoji badges (מרגלים / פורצים / שומרי סודות), title "איך שומרים סודות?", 5 numbered agenda cards (🏛️ 🔍 🔐 🧐 🤝) that jump to each tab, and the story box: Effi left a box full of **coins**, locked with a secret code, plus an **encrypted letter**; listen in class and maybe you'll decrypt it. The "עוד" switch (extra tabs) is shown only on this tab. |
| 1 | 🎡 צופן קיסר | Caesar wheel (SVG), opens at **shift 2**. Drag the inner ring, ±1, random. "✍️ נסו בעצמכם": the sample sentence "שלום לכולם" opens **already encrypted and hidden**; the kids type their decryption in "✏️ תורכם לפענח!" and press "✅ בדקו" (compares letters only; ignores spaces, punctuation, final forms). "🔒 הצפן!" hides the plain text, "👁️ הצג שוב" shows it. One button "🔓 פענוח" / "🔒 חזרה להצפנה" switches to automatic decrypt mode. Teacher panel **✉️ פתק מוצפן ארוך** (details below). |
| 2 | 🔍 פיצוח הצופן | Shows all 22 shifts; "✨ סמן את המשפט ההגיוני" picks the most Hebrew-looking line. Puzzle maker: the plain sentence starts hidden and hides again after "🎲 הצפן". |
| 3 | 🔑 הצפנה א-סימטרית | Open-padlock analogy. Factoring game with levels. **Real-time race**: "✖️ כפל" (instant) next to "➗ פירוק" with a live stopwatch and attempt counter, trying every divisor at the computer's real speed (BigInt). On load it quietly benchmarks the computer; default option "⏱️ כחצי דקה במחשב הזה (מומלץ)" sizes the secret prime for ~30 s on *this* computer; the other options (2–10 digits) show estimated times. Stop button. Then the table for a "very fast computer" (1e9 tries/s; the user said the mismatch with the classroom computer is fine). |
| 4 | 🕵️ איפה אפי? | Zero-knowledge "Where's Waldo". Emoji crowd drawn at high resolution (3× on retina, 1.5× otherwise). Difficulty קל / בינוני / קשה. Every board has **exactly 3 emojis touching Effi** (Effi's digit). Proof mode with a cover sheet and a hole. Teacher print panel. |
| 5 | 🎞️ שקפים סודיים | Visual cryptography. On-screen demo reveals **"כל הכבוד!"**. Both sheets always fit on screen together: side by side on wide screens, else one under the other (`vcFit`/`vcRefit`; resizing redraws the same random pattern). Teacher panels: message choice, and **💰 קופסת המטבעות של אפי – זוג השקפים** (one pair: `ספרה 3: 1`). |
| 6 | 🎓 מה למדנו? | Summary for kids: ancient ciphers, computers crack them in a second, the public lock (asymmetric), proving without revealing, splitting a secret, **2FA** (something you know + something you have, like Effi's multi-stage box). Tips card (long password, ask parents to turn on 2FA, don't click strange links). Finale: "אפי גאה בכם!", they earned the coins, "🎉 חוגגים!" button rains emojis. |

## Extra tabs (behind the "עוד" switch, off by default)
The user **didn't like these** but wanted to consult someone before deleting. The switch is saved in localStorage `cryptoLabExtras`; `body:not(.extras) .extra{display:none}` hides them.
- 🔠 ספירת אותיות, 🎨 ערבוב צבעים, 🏔️ מערת הקסמים, 🏆 אתגר הסיום, plus a print-a-wheel button (Caesar) and a one-time-pad note (tab 5).
- **If dropped:** remove the 4 sections and their nav buttons, the `.extra` elements, and the toggle JS/CSS.

## The physical activity: Effi's coin box, code **731**
A box of coins locked with a 3-digit lock.
1. **Opening:** Effi left a box of coins and an encrypted letter.
2. **Digit 1 = 7, Caesar tab:** the long encrypted note (shift 5): "כל הכבוד! פיצחתם את השלב הראשון. הספרה הראשונה היא שבע. בשביל הספרה הבאה, חפשו בכמה סמיילים אני נוגע".
3. **Digit 2 = 3, Effi tab:** 3 emojis touch Effi.
4. **Digit 3 = 1, transparencies:** the teacher prints **one pair** revealing `ספרה 3: 1`.
5. **Summary tab:** Effi is proud, they earned the coins.

### Teacher panels (collapsed, "לא להראות לכיתה")
- **Caesar, `#c-note-box` "✉️ פתק מוצפן ארוך":** note text starts hidden ("👁️ הצג שוב" / "🙈 הסתר"), shift (default 5), live encrypted preview, print note + solution. Buttons send the encrypted note to the wheel in decrypt mode ("🎡 לפענוח עם הגלגל"), to the brute-force tab ("🔍 לפיצוח"), or copy it ("📋 העתק").
- **Transparencies, `#box-setup`:** lock code (default 731, accepts 3–4 digits), kids count, Effi's digit position (default 2). The message list defaults to the single line `ספרה 3: 1`; "✨ צור הודעות מהקוד" would overwrite it with pairs for the whole class. Saved in localStorage **`cryptoLabBox2`** (renamed so an old 4-digit code saved on a computer doesn't override 731).
- **Effi, `#zk-print-box`:** Effi's digit (default 3, synced from the lock code) and mode touching / sign / none.

## Look & feel
- **Theme: turquoise/ocean** (the user's choice): `--p:#0891B2`, `--p-l:#06B6D4`, header gradient `#0891B2 → #06B6D4`, soft aqua page, lightly tinted cards. Theme CSS is the block "Background theme" + "Ocean theme" near the end of `<style>`.
- **Rejected looks:** dark arcade (neon, pixel font), plain white background, burgundy, and a pastel "accent stripe per topic" version. Don't bring them back.
- **Projector-friendly:** larger text, darker grey text, stronger borders, content up to 1560px wide, one-row header on wide screens, slimmer header on small/short screens.
- **Text style:** **no long dashes (–/—) in site text**; use commas, colons in headings, parentheses or periods. Say "מטבעות" (coins), never chocolate.
- Rubik font embedded as base64 (Hebrew + Latin, variable weight), so it works offline.

## Windows / old-computer safety
- Assume **Chrome on Windows 10/11** (the user confirmed: newer than Windows 7, Chrome available).
- Emoji newer than Emoji 5 were replaced in fixed text. The Effi game detects emoji the computer can't draw (`emojiOK`) and drops them.
- ES5 banner in `<head>` warns if the browser is too old (no BigInt / `?.`). A second banner warns if the computer has no colour emoji. Both have a close button.

## Code map (`index.html`)
- CSS in `<style>`, sections `/* ===== … ===== */`; later blocks override earlier ones (projector, opening emoji, background/ocean theme, summary tab).
- HTML: `<header>` (title, fullscreen button, "עוד" switch `#extras-switch`, `<nav>`), then `<section class="panel" id="tab-…">` per tab.
- JS in a single `<script>` at the end: helpers (`ALPHA`, `shiftText`, `finalize`), `showTab`, Caesar (`setCaesarHidden`, `setCaesarMode`, `updateCaesar`), brute force (`bfSetHidden`), asymmetric (`cfCrunch`, `cfCalibrate`, `cfFillDigits`), Effi (`emojiOK`, `zkNewGame`, `ZK_RES`), visual crypto (`vcFit`, `vcDraw`, `vcRefit`, `vcLayoutStack`), box (`box*`), Caesar note (`note*`, `noteCipher`), summary confetti (`#learn-party`), extras, init at the bottom.
- Everything shares one global script; watch for name clashes.

## Testing notes
- On this Mac, **puppeteer-core** driving the installed Google Chrome works (`npm i puppeteer-core@23` in a temp folder, `executablePath:'/Applications/Google Chrome.app/Contents/MacOS/Google Chrome'`). Used for screenshots at 1024×768, 1280×720 and 1920×1080, CPU throttling (6×) to simulate a slow PC, and clicking through flows.
- jsdom also works for quick logic checks (stub canvas, `window.open`, `scrollIntoView`, `scrollTo`; pass a `url`).
- Run `node --check` on the extracted script to catch syntax errors.

## Open items
- Test once on the real classroom computer and projector.
- Before class, print the transparency pair (`ספרה 3: 1`) and the Effi page; check true size (print at 100%) and alignment.
- Decide on the extra tabs.

## Backup & website
- **Public GitHub repo** `Moran-Baruch/effi-codes` (branch `main`), with **GitHub Pages**: https://moran-baruch.github.io/effi-codes/ . Commit and push after changes; the site updates within a minute or two.
- The first repo, `Moran-Baruch/cyphers`, has a stuck Pages deployment (GitHub never publishes it) and is no longer updated. It can be deleted from GitHub's settings.
- **Copyright:** © 2026 Moran Baruch, all rights reserved (`LICENSE` file and a footer on the site). Not open source.
- An older secret gist (`ab2feb0d4eda54fb64240bd043f913df`) also holds a copy of the site; it is no longer updated.
