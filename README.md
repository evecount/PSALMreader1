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

**Dropped**
- Accounts / Firebase Auth
- Firestore reflection sync and the leads collection
- Genkit/Gemini AI chat (initial reflection + continue-conversation flows)
- The AI pastoral-response fallback on the gift page

No accounts, no backend, no external calls. Everything runs from static
files on GitHub Pages.

Build stamp: psalmreads-static · build 2026.12.27-1
