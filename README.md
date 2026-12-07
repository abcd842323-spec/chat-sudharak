# Chat Sudharak — Daily Chat Checker

Roz ki chat likho, galti sudharo — English, Hindi (Devanagari) aur Hinglish.
By Mahesh Kumar.

## Files

- `index.html` — web tool (single file, GitHub Pages ready). **Publish nahi hua — sirf local verify hua hai.**
- `engine.js` — shared correction engine (source of truth).
- `index.tpl.html` — index.html ka template (engine placeholder ke saath).
- `build.js` — engine ko templates me inject karke final files banata hai: `node build.js`
- `extension/` — Chrome extension (Manifest V3): `manifest.json`, `popup.html`,
  `popup.js`, `content.js`, `README.md`. **Publish nahi hua** — unpacked load
  karne ke steps `extension/README.md` me hain. Chrome Web Store publish ke
  liye $5 one-time fee + Ram ka faisla chahiye.

## Kaise check hota hai

- **English:** LanguageTool free public API (online, `language=auto`) + built-in
  list (133 rules). Dono ke results merge hote hain, overlap dedupe hota hai.
- **Hindi (Devanagari):** built-in list se only. LanguageTool free API Hindi
  support nahi karta (`'hi' is not a language code known to LanguageTool` —
  6 Dec 2026 ko verify kiya). Ye tool me saaf likha hai.
- **Hinglish (Roman Hindi):** built-in list se only. LanguageTool ko `auto`
  par Roman Hindi diya to wo use English samajh kar bigaad deta hai
  (aapko→capo, kal→KAL, tha→they — 6 Dec 2026 ko verify kiya), isliye
  Hinglish par online check band rakha hai.

## Local verify (6 Dec 2026) — sab pass

- Engine tests (Node): **9/9 passed** (3 required samples + extra cases).
- Web tool DOM test (jsdom, real LanguageTool API): **7/7 passed** — 3 samples
  (corrections + cards + highlights), 2 example chips, copy button, Adsterra
  snippet + "By Mahesh Kumar" + no Muse mention.
- Extension test (jsdom): **5/5 passed** — popup check + copy, content-script
  ✓ Check button, panel me correction + Replace button, Replace se text wapas.
- `manifest.json` valid (MV3, v1.0.0); `popup.js` + `content.js` syntax OK
  (`node --check`).
- Test scripts: `/tmp/chat-sudharak-test/` (`dom-test.js`, `ext-test.js`) —
  ephemeral hain, dobara chalane ke liye `node dom-test.js` / `node ext-test.js`.

Required samples:
- "I recieve your message yesterday" → "I receive your message yesterday"
- "मुझे किताब चाहिये" → "मुझे किताब चाहिए"
- "mene aapko kal message kiya tha" → "maine aapko kal message kiya tha"
