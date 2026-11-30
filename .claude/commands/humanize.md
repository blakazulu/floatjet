# Article Humanizer

Rewrite FloatJet article prose so it reads as human-written and scores 8% or less on ZeroGPT, without changing facts, links or page structure.

**Input:** $ARGUMENTS

All paths below are relative to the repo root (`C:\Code\Personal\floatjet`). Process articles one at a time, in order.

---

## Hard rules (override anything in the style guide)

These win over any tip in `docs/writing/writing-style-guide.md` or `docs/new-article-guide.md` that contradicts them.

1. **No invented experience.** All articles carry the "FloatJet Editorial Team" byline and the old personas are fictional. Never add first-person testing claims ("I tested it for 3 weeks"), anecdotes, trips ("when I was in Lisbon"), personal spend figures, or people that are not already in the article. Opinions, direct "you" address, fragments and humor are fine. Invented experience is an FTC and trust problem, not a style choice.
2. **No new facts.** Do not add or change product names, prices, plans, specs, stats, dates or claims. If a sentence carrying a fact gets flagged, rephrase it around the same fact.
3. **No em-dashes (—) or en-dashes (–).** Use a hyphen, comma, period or parentheses. Remove any you find in the prose you rewrite.
4. **No emojis** in article text.
5. **Preserve structure:** frontmatter logic, imports, component tags and props, `<Image>` usage, HTML attributes, heading `id`s and TOC `slug`s, every `href` (especially `/go/...` affiliate links and their `rel="nofollow sponsored"`), internal links, and code blocks.
6. **Do not touch** `src/data/articles.ts` `title` / `description` (SEO), and **never bump `updatedDate`** - humanizing is not a content review.

---

## Step 1: Resolve the input

Accepted forms:

- Slug: `vpn-public-wifi-guide`
- Path: `/blog/vpn-public-wifi-guide` or `src/pages/blog/vpn-public-wifi-guide.astro`
- Section + number from `docs/article-summey.md`: `blog/012`, `gear/2-5` (range), `tools/3,7,9` (list)
- Several of the above, comma-separated

A bare number (`12`) is ambiguous because `article-summey.md` numbers each section separately (Blog, Gear, Guides and Tools each start at 001). If you get one, list the matching article in every section and ask which one. Do not guess.

For each article, confirm the file exists at `src/pages/<section>/<slug>.astro`. If it doesn't, report it and skip.

Check `docs/human/humanize-log.md`. If the slug is already logged as PASSED, ask whether to re-humanize it; otherwise skip it.

## Step 2: Read the article and extract the text

Read the whole `.astro` file. Prose lives in three places, and all three are in scope:

- **Body markup** - paragraphs, headings, list items, table cells, callouts
- **`headings` array** in the frontmatter - TOC labels. Their `text` must stay identical to the matching `<h2>`, and the `slug` must never change
- **`faqs` array** in the frontmatter - questions and HTML answer strings, which feed the FAQ schema

Extract only readable text (no imports, tags, attributes, code blocks) and write it to:

- `docs/human/original-text-only.txt` - untouched snapshot, used for the before word count
- `docs/human/humanized.txt` - the working copy you edit

Keep headings on their own lines and paragraphs separated by blank lines, in page order, so you can map each block back to its place in the file.

## Step 3: Humanize the working copy

Read `docs/writing/writing-style-guide.md` fresh every time (it changes between runs). Focus on Part 2 (patterns to eliminate), Part 3 (patterns to add), Part 6 (checklist) and Part 8 (learned patterns). Apply them to `humanized.txt`, subject to the hard rules above.

Aim for similar length: a word count change of about 10% either way is normal. Larger swings usually mean content was added or cut, so check for that.

## Step 4: Detect, fix, repeat (max 5 detector calls)

Run from the repo root:

```bash
node scripts/zerogpt-detect.js --file docs/human/humanized.txt
```

Read the `AI Content: X%` line and the numbered "SENTENCES FLAGGED AS AI-GENERATED" list. Add `--debug` if you need the raw JSON (`data.fakePercentage`, `data.h`).

- **8% or less:** passed. Go to Step 5.
- **Above 8%:** rewrite **only the flagged sentences** in `humanized.txt`, and keep everything that already passed exactly as it is. Never re-extract from the original. Run again.
- **API error:** if it's auth, quota or network, stop the whole run, since every remaining article would fail too. Report the error.
- **After 5 calls without passing:** keep the best-scoring version, apply it anyway only if it scores better than the original text, and mark it NEEDS REVIEW.

After each call, note (for yourself, not the guide yet): the score, which sentence shapes got flagged, and what the rewrites that cleared had in common.

## Step 5: Apply back to the .astro file

Map each block of `humanized.txt` to its source and edit the `.astro` file in place with targeted edits:

- Body text: change only text nodes, never tags or attributes
- If you reworded an `<h2>`, update the matching `headings[].text` to the same string, and leave the `slug` alone
- FAQ answers are HTML inside JS strings: keep the `<p>` wrappers and escape quotes correctly for the string delimiter used

Then check:

1. Re-extract the text from the edited `.astro` file and run the detector once more on it. The applied version is what gets published. If it scores above 8% because the mapping drifted, fix the drift. It still counts toward the 5-call limit.
2. Diff the old and new `href` lists and product names: every link and name must still be there.
3. Grep the file for `—` and `–`: there should be none in the prose you rewrote.

Do not run the dev server or `npm run build`. Ask the user to run the dev server and review the page.

## Step 6: Record the result

**Log.** Append a row to `docs/human/humanize-log.md`. Create it with this header if it doesn't exist:

```markdown
# Humanize Log

| Date | Article | Status | Detector calls | Scores | Words before -> after |
|------|---------|--------|----------------|--------|-----------------------|
```

Example row: `| 2026-09-24 | blog/vpn-public-wifi-guide | PASSED | 3 | 24.3 -> 12.1 -> 6.2 | 1,450 -> 1,512 |`

Do not edit `docs/article-summey.md`. It is generated from `src/data/articles.ts` by `scripts/generate-article-summary.py`, so manual edits get overwritten.

**Reading time.** If the word count changed enough to shift `readingTime` in `src/data/articles.ts` by a minute or more, mention it in the report and let the user decide whether to change it.

**Style guide.** Update `docs/writing/writing-style-guide.md` **once per article**, not after every call, and only with learnings that are genuinely new:

- Merge new learnings into the existing topic sections of Part 2 and Part 8 (openings, headers, labels, technical explanations, and so on) as one or two bullets with a real flagged -> fixed example
- Do not add another "Patterns From Article #NNN" section. The guide is already over 2,500 lines, and per-article logs make it harder to use
- Skip the update if this run only confirmed patterns the guide already has
- Never add advice that conflicts with the hard rules (for example "add personal anecdotes")

## Step 7: Final report

Plain text, no emojis, no em-dashes:

```
HUMANIZER COMPLETE

blog/vpn-public-wifi-guide - PASSED at 6.2%
  Calls: 24.3% -> 12.1% -> 6.2% (verified after apply: 5.9%)
  Words: 1,450 -> 1,512
  Learned: label-colon lines ("Speed: fast") flagged; question fragments passed

gear/best-mechanical-keyboards - NEEDS REVIEW (best 9.1% after 5 calls)
  Calls: 31.2% -> 22.4% -> 15.8% -> 11.3% -> 9.1%
  Words: 2,569 -> 2,487
  Still flagged: 4 sentences in the "How we picked" section

Summary: 2 processed, 1 passed, 1 needs review, 0 errors, 10 detector calls
Updated: humanize-log.md, writing-style-guide.md (2 new patterns)
Reading time check: none needed
```

Then ask the user to review the page(s) in the dev server. Once they approve, suggest a commit message (no AI attribution line). Do not commit.
