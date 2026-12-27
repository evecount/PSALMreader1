# Psalm Reading Club — Static Edition

A Firebase-free relaunch of Psalmreads (`evecount/PSALMreader1`).

The original app was a Next.js 15 app built for Firebase App Hosting, with
Firestore-backed reflection history and Genkit/Gemini AI flows. This static
edition keeps the heart of the experience and drops the backend entirely:

**Carried over**
- Daily passage (deterministic by date) from the original `passages.ts` data —
  all 143 passages, wording unchanged.
- The hold-to-find interaction: press and hold the circle while book names
  tumble, release to receive a passage (shuffled deck, position kept in
  localStorage).
- Gift a Verse: enter a name and receive a personalized verse card. The 50
  family-name verses from the original data are matched by name; any other
  name gets a deterministic pick from the general passages. Gift links work
  via `?gift=Name`, entirely client-side.
- Reflections: write and save a reflection on a passage. Saved only in the
  browser's localStorage, on the device.

**Added in build 2026.12.27-2 — the question-and-name layer (`library.js`)**
- Ask a Question: type a question in plain words and receive a reading.
  Matching is plain keyword code over a finite corpus — no AI, no network.
  40 common questions (anxiety, grief, forgiveness, guidance, money, work,
  doubt, hope...) and 21 milestone questions (birthday, wedding, new baby,
  exams, bereavement, moving home, retirement, New Year, starting over...),
  each mapped to 2–3 readings.
- Names: 120 common English names and 120 common Chinese names (characters
  plus pinyin; lookup accepts characters or pinyin). Each name maps to 2–3
  readings in the gift flow. The original 50 named gift verses stay as-is and
  take precedence for those names.
- Readings: 136 unique readings are referenced by the library — 58 from the
  original passages data and 78 additional NIV readings in `library.js`.
- No-repeat rule: served readings are tracked per person, per category, in
  localStorage (`psalmreads.served.v1`). A returning person never receives
  the same reading twice; when a shelf is empty the app says so kindly
  instead of repeating. Unknown questions fall back to the hold-to-find flow.
- Mobile-first refresh: fluid type, a stacking header, a thumb-sized hold
  button and full-width ask controls on small screens. The clean design
  language of the first static build is kept and refreshed, not copied from
  the year-old original app.
- Dedication: a placeholder section sits in the page itself, at the bottom
  (never a pop-up), marked in the HTML. The exact dedication text (family +
  St Hilda's Church) and the family Easter egg are being recovered from the
  original repo into `EGGS.md`; the placeholder is replaced with the exact
  wording when that lands.

**Dropped**
- Accounts / Firebase Auth
- Firestore reflection sync and the leads collection
- Genkit/Gemini AI chat (initial reflection + continue-conversation flows)
- The AI pastoral-response fallback on the gift page

No accounts, no backend, no external calls. Everything runs from static
files on GitHub Pages.

Build stamp: psalmreads-static · build 2026.12.27-2
