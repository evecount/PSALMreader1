# Psalm Reading Club — Static Edition

A Firebase-free relaunch of Psalmreads (`evecount/PSALMreader1`).

The original app was a Next.js 15 app built for Firebase App Hosting, with
Firestore-backed reflection history and Genkit/Gemini AI flows. This static
edition keeps the heart of the experience and drops the backend entirely:

**Carried over**
- Daily passage (deterministic by date) from the original `passages.ts` data —
  all 143 passages, wording unchanged.
- The hold-to-find interaction: press and hold, release to receive a
  passage (shuffled deck, position kept in localStorage). Since build
  2026.12.27-4 the holding is shown as the turning pages of an open book;
  builds up to 2026.12.27-3 showed tumbling book names in a circle.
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

**Restored in build 2026.12.27-3 — the original's hidden pieces (`EGGS.md`)**
- Dedication: the placeholder is replaced with the original footer's exact
  dedication (recovered verbatim in `EGGS.md` §1): "Lovingly Dedicated —
  Su Sisters (Patricia, Lily, Daisy, Gracie & Susan); Godparents (James &
  Maggie Kiong); Special Thanks to Family & Friends", with the three church
  names (St Hilda's Church, St Peter's Church, St. Michael's Cathedral
  Basilica) as their original links. It sits in the page, at the bottom,
  never a pop-up.
- `family.html`: a static recreation of the original `/family` page,
  "A Dedication of Names" — the opening prose, "A Mother's Wisdom", then all
  50 named verses grouped Grandparents (Mama, Kong Kong) first, then
  Family & Friends, each with its meaning line (the original data carries no
  meaning text, so the line renders only when one exists) and verse text +
  reference. The word "Family" in the dedication links here, exactly the
  original's hidden route; the page links back to `index.html`.
- Header egg: clicking "Psalm" or "Club" in the header 11 times, each
  click within 2 seconds of the last, opens `family.html`. The original
  used 7 clicks and led to sign-in; Gwen set this edition's count to 11,
  for the 11 apostles, and this edition has no accounts. No visible hint.
- Credit: "A Loving Child" — the original's author credit — now appears in
  the footer and in the meta author tag of both pages.
- Palette: the pages are re-dressed in the original's pastel theme (soft
  lavender hsl 260 family, primary soft blue 210 70% 65%, accent purple
  267 51% 47%, pink ring accent 300 70% 70%, radius 0.8rem rounding) while
  keeping this build's clean mobile-first layout and accessibility.

**Changed in build 2026.12.27-4 — the book, not the wheel**
- Hold-to-find presentation only: Gwen asked that it not look like a bingo
  machine or anything gambling-like, so the circular button with tumbling
  book names is gone. While the visitor holds, an open book's leaves turn
  (a pure CSS animation in the pastel palette, three staggered leaves
  flipping around the spine). On release the pages settle and the passage
  is revealed on an "open page" card with a soft centre-spine shading, as
  if the book opened there.
- The passage still comes from the same shuffled deck with the same
  no-repeat shelf in localStorage; selection logic is untouched. The ask
  fallback copy now says "hold the book below" instead of "the circle".
- `prefers-reduced-motion`: no page-turning — the book is shown still and
  open, and the panel/passage animations are stilled too.
- Everything else is unchanged: daily passage, Ask a Question, Gift a
  Verse, the no-AI statement, the dedication, the family link and the
  11-click header egg.

**Changed in build 2026.12.27-5 — Gwen's logo goes on the site**
- The header now shows Gwen's finalized Psalm Reading Club banner (the
  pastel open-book icon, "Psalm" in an italic script serif and "Reading
  Club" in a clean dark sans; it superseded both the all-serif and the
  all-sans drafts she was shown first) in a soft white rounded panel,
  replacing the typeset title and
  the book emoji. The 11-click header egg now lives on the logo itself:
  click the logo 11 times, each click within 2 seconds of the last, to open
  `family.html`. No visible hint, as before.
- A favicon cropped from the book icon, Open Graph tags (title, description,
  image) and a warmer meta description were added to both pages; the old
  "private, personal space" wording is gone.
- Asset route: the connector's file tools are text-only and provably store
  base64 as literal text (tested 27 Dec), so no binary can be pushed to the
  branch. The banner (1000px JPEG, ~18 KB) and the favicon are therefore
  embedded in the pages as data URIs. The prepared files (`logo.jpg`,
  `favicon.png`, `apple-touch-icon.png`, generated from the finalized banner)
  sit in this folder locally; if a binary route ever opens, swap the data
  URIs for file references and add the apple-touch-icon link (iOS ignores
  data-URI touch icons, so that link is deliberately not shipped). The
  finalized banner source is `psalm-reading-club-logo-final.jpg`.

**Changed in build 2026.12.27-6 — icon plus live text in the header**
- Per Gwen's choice, the full banner image in the header is replaced by
  just the pastel open-book icon beside real HTML text reading "Psalm
  Reading Club". "Psalm" is set in an italic Georgia serif in the logo's
  deep purple (#292254); "Reading Club" in a clean dark sans in the logo's
  slate (#363C56), sampled from `psalm-reading-club-logo-final.jpg`. No
  external fonts or resources, as everywhere on this site.
- The 11-click egg now lives on the whole header lockup, icon and text
  together; same behaviour, no visible hint.
- The icon is a fresh crop from the finalized banner (`logo-icon.jpg`
  locally), embedded as a data URI like the other assets. Favicon, Open
  Graph tags and meta descriptions are unchanged from build -5.

**Changed in build 2026.12.27-7 — the book is the hero, and the adversarial fixes**
- Hero: the turning-pages book (hold-to-find) now opens the page, the first
  section under the header. The daily passage, Ask a Question and Gift a
  Verse follow after it. The deck, the no-repeat shelf and every
  interaction are unchanged; the ask fallbacks now say "hold the book
  above".
- No-JavaScript fallback: a `<noscript>` block carries one complete real
  passage from the corpus (Psalm 23, wording as in the data) plus a kind
  line that the full readings need JavaScript on, so a visitor with
  scripts off still meets scripture.
- Footer wording: the dedication's closing line now reads "The readings
  are chosen to inspire and comfort...", in place of "The reflections are
  generated...". The rest of the dedication is verbatim, as before.
- Page source: the internal build-diary comments are stripped from both
  pages. The code is clean and quiet.

**Changed in build 2026.12.27-8 — the SEO pass**
- Titles: the index is now "Psalm Reading Club | Daily Bible Readings,
  Psalms and Verses for Your Questions — Psalmreads"; the family page is
  "A Dedication of Names | Psalm Reading Club", with its own Open Graph
  title to match.
- Canonical links on both pages (https://psalmreads.com/ and
  https://psalmreads.com/family.html), Twitter card tags mirroring the
  Open Graph tags, and a refined index meta description carrying the
  substance: daily Bible reading, a reading for the question you are
  carrying, gift a verse by name, no AI, NIV.
- Structured data on the index: a WebSite + Organization JSON-LD graph
  (name "Psalm Reading Club", alternateName "Psalmreads"), and an FAQPage
  whose ten questions and answers are the library's real question topics
  with their readings written out, word for word as they appear on the
  page. Nothing was invented for the schema.
- Semantics: exactly one h1 on the index, the header lockup's live text
  ("Psalm Reading Club"); the old panel h1 is now an h2 with the same
  styling. The book icon carries the alt text "Psalm Reading Club open
  book".
- Crawlable substance: a new static section low on the index, "Readings
  for the moments you are carrying", lists ten of the library's question
  topics (anxiety, grief, fear, loneliness, forgiveness, guidance,
  gratitude, peace, courage, a fresh start), each with one complete
  passage written out in full static HTML from the corpus. It sits above
  the dedication and leaves the hero, ask and gift flow untouched.
- Still zero external resources, still no AI anywhere in the machinery,
  and the dedication, the eggs and the no-repeat shelves are unchanged.

**Build 2026.12.27-9** — index.html only: added the Google Search
Console verification meta tag to the head (it must stay there
permanently). family.html remains at build 2026.12.27-8.

**Dropped**
- Accounts / Firebase Auth
- Firestore reflection sync and the leads collection
- Genkit/Gemini AI chat (initial reflection + continue-conversation flows)
- The AI pastoral-response fallback on the gift page

No accounts, no backend, no external calls. Everything runs from static
files on GitHub Pages.

Build stamp: psalmreads-static · build 2026.12.27-9 (index.html; family.html remains at 2026.12.27-8)
