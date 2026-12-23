# Baby Answers

I built Baby Answers because I kept looking up the same parenting questions in different books. I wanted to see what each source said and still have something useful to read when I was offline.

[Browse the guides](https://carolinebyrnes25.github.io/baby-answers/) · Try searching for **bedtime routine** without signing in.

### [Topics, sources and night mode](https://carolinebyrnes25.github.io/carolinebyrnes25/#baby)

Sometimes I know exactly what I want to ask. Other times I just want to see every sleep question. I kept search and browsing on the same screen, labeled each question with its source, and made the short takeaway easy to find in the dark.

<a href="https://carolinebyrnes25.github.io/carolinebyrnes25/#baby"><img src="https://raw.githubusercontent.com/carolinebyrnes25/carolinebyrnes25/main/docs/screens/topics.webp" width="30%" alt="Topic browser"> <img src="https://raw.githubusercontent.com/carolinebyrnes25/carolinebyrnes25/main/docs/screens/sources.webp" width="30%" alt="Questions with guide names"> <img src="https://raw.githubusercontent.com/carolinebyrnes25/carolinebyrnes25/main/docs/screens/night.webp" width="30%" alt="Bedtime search in night mode"></a>

## How a question gets answered

1. **Search runs in the browser.** The app ranks guide cards from Moms on Call, Emily Oster’s *Cribsheet* and notes from a sleep consultant. Visitors can read the matches directly.
2. **Synthesis is optional.** For approved accounts, a Firebase function calls Gemini with the guide library ordered by relevance. The app keeps the model key on the server.
3. **The guides stand on their own.** A service worker caches the app for repeat visits. Without a connection, readers can still browse the material.

This is a personal reference tool. A model can misinterpret the source material. It cannot assess a child or replace a pediatrician.

## What's in here

| Path | Purpose |
|------|---------|
| `index.html` | The entire front-end — UI, styling, and all content inline (`var MOC`, `var CRIB`, `var PLAN`). |
| `functions/` | The `askBaby` Cloud Function (Gemini proxy, allow-list, CORS) + its config. |
| `firebase.json`, `.firebaserc` | Firebase project config (project id `baby-answers`). |
| `.github/workflows/deploy-functions.yml` | CI that auto-deploys the function on `functions/**` changes. |
| `manifest.webmanifest` | Makes it installable (name, icons, colors). |
| `sw.js` | Service worker for offline support (bump `CACHE` on every change). |
| `icons/` | App icons (192, 512, 512-maskable, apple-touch, favicon). |
| `sources/` | The free Moms on Call handout PDFs that answers link out to. |

**Never commit secrets.** The only key (Gemini) lives in Cloud Functions Secret Manager, not the
repo. The Firebase *web* config in `AI_CONFIG` is a public client identifier and is safe to commit.

## Editing the content

All answers live inline in `index.html`, in three arrays near the bottom:

- `var MOC = [ … ]` — Moms on Call. Each: `{ topic, q, tags:[…], a:[…bullets], bl }`.
- `var CRIB = [ … ]` — Cribsheet. Each: `{ topic, q, tags:[…], chunks:[…bullets], bl:[…] }`.

Safest edit is a small Node script: regex-extract the array, `JSON.parse`, modify, `JSON.stringify`,
write back. Then **bump `CACHE` in `sw.js`**, commit, and push:

```bash
git add . && git commit -m "update content" && git push
```

GitHub Pages auto-updates within a minute or two.

### Formatting answers

The renderer understands a light markup in answer bullets and AI output:

- `- ` bullets and `**bold**` labels.
- `§ Section label` on its own line → a sub-heading.
- `7 am — activity` (a clock time, an em dash, then text) → an aligned schedule row.
- A final `Bottom line: …` line → a boxed summary.
- A final `Note: …` line (AI answers) → a small "Disclaimer" tooltip.

## Copyright

The free handout PDFs are public (kept in `sources/`, linked). The Moms on Call **book** is
copyrighted — the app stores only **paraphrased factual guidance**, never verbatim book text or the
page photos.
