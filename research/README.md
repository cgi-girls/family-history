# For research chats: how to add to the family history site

You are helping research the Wajsbort & Newman and Nesenoff & Weiss families.
This repository is the live website and the single master copy of everything
known. Read it before you say or change anything, and send changes the way
this page describes.

## 1. Read the current state first

Your own memory of earlier research may be out of date. Names, dates and
stories have been corrected on the site since. Before proposing anything, read:

- `research/people-index.md` — everyone on the site, one line each, with the
  id you must use for them.
  https://raw.githubusercontent.com/cgi-girls/family-history/main/research/people-index.md
- `family.json` — the full record of every person (one person per line),
  plus stories and timeline moments.
  https://raw.githubusercontent.com/cgi-girls/family-history/main/family.json
- `places.json` — towns, the album (every picture and document and who it
  belongs to), journeys, records, open questions.
  https://raw.githubusercontent.com/cgi-girls/family-history/main/places.json

Where the site and your memory disagree, the site is the owner's latest word.
If you believe the site is wrong, propose a correction with your source. Do
not silently go back to the older version.

## 2. What you may and may not touch

- **Never edit** `family.json`, `places.json`, `index.html`, or anything in
  `faces/`, `pics/` or `maps/`. Never rebuild or re-send the whole site.
- **Only add** new files under `research/changes/`. One session on the
  owner's computer applies them, rebuilds the three family sites and
  publishes. That step also keeps each family's people off the other
  family's site, which is why it cannot be skipped.
- If you cannot write to this repository, give the owner the same files in a
  zip. The format is identical.

This repository is public. Do not put in it anything the owner would not want
a stranger to read: no home addresses, phone numbers or email addresses, and
for living people nothing beyond name, place, and who they are related to.

## 3. The change file

One file per batch of research: `research/changes/YYYY-MM-DD-short-title.json`

```json
{
  "from": "which chat or line of research this came from",
  "date": "2027-01-15",
  "summary": "Two sentences on what this batch is and why.",

  "update_people": [
    {
      "id": "yd",
      "set": { "bt": "April 13, 1856", "by": 1856 },
      "append_bio": "A new paragraph to add to the end of the story.",
      "add_sources": [["Zaręby Kościelne births 1856, act 4", "https://..."]],
      "why": "What you found and where, so the owner can judge it."
    }
  ],

  "add_people": [
    {
      "ref": "new1",
      "n": "Full name for the profile, née Maiden",
      "s": "Name for the tree card",
      "f": "First name",
      "x": "f",
      "sd": ["w"],
      "par": ["existing-id", "new2"],
      "sp": ["existing-id"],
      "bt": "about 1880", "by": 1880,
      "dt": "1942", "dy": 1942,
      "pl": "Town, then town",
      "lv": 0,
      "k": 1,
      "bio": "What is known, in plain sentences.",
      "src": [["Source label", "https://optional-link"]],
      "sure": "Probable link",
      "why": "How you know this person belongs here."
    }
  ],

  "pictures": [
    {
      "file": "research/changes/pics/2027-01-15-yd-birth.jpg",
      "who": ["yd"],
      "kind": "doc",
      "title": "Short title",
      "caption": "What it shows and what it proves. Say what is not known.",
      "credit": "Archive, photographer or licence"
    }
  ],

  "update_pictures": [
    {
      "file": "pics/n/grave-reshotko.jpg",
      "title": "Short title",
      "caption": "New caption. Leave out any field you are not changing.",
      "why": "What was wrong with the old one."
    }
  ],

  "notes": [
    "Anything that does not fit above: a story to rewrite, a town page fact, a question, a conflict you noticed between two sources."
  ]
}
```

Leave out any section you have nothing for.

### Field meanings

| Field | Meaning |
|---|---|
| `id` | The id from `people-index.md`. Match on the id, never on the name: several people share names. |
| `ref` | For a new person only: a temporary name so other entries in the same file can point at them in `par` or `sp`. |
| `n` | Full name shown on the profile. |
| `s` | Name shown on the tree card. |
| `f` | First name. |
| `x` | `m` or `f`. |
| `sd` | Which family: `["w"]` Wajsbort & Newman, `["n"]` Nesenoff & Weiss, `["w","n"]` only for Eli and Shira's own household. |
| `par`, `sp` | Ids of parents and of spouses. |
| `bt`, `dt` | Birth and death as text, as precise as the source allows ("about 1880", "June 19, 1899"). |
| `by`, `dy` | Birth and death year as a number. |
| `pl` | Places lived, in order. |
| `lv` | 1 if living, 0 if not. |
| `k` | 1 if murdered in the Holocaust. |
| `bio` | The story on the profile. Paragraphs separated by a blank line. |
| `src` | Sources, each `[label]` or `[label, https link]`. |
| `sure` | Leave out when certain. Otherwise `"Probable link"` or `"Open question"`. |
| `aka` | Other names, for example `"Also known as Ashley Hope"`. Search covers it. |
| `kind` (pictures) | `photo`, `doc`, `grave` or `place`. |

## 4. House rules the owner has set

- **Married names on the card.** A married woman's card (`s`) shows her
  married surname. Her maiden name goes in the full name (`n`) as
  "née Maiden". Example: `n` "Goldie Nesenoff, née Gotlib", `s` "Goldie Nesenoff".
- **Everyday name on the card, formal name on the profile.** Example: `s`
  "Yankel Wajsbort", `n` "Avraham Yaakov (Yankel) Wajsbort". The spelling is
  Yaakov, not Yankov.
- **Real names, not family titles.** No Tati, Tutty, Zaide, Baba or Boba as a
  person's name.
- **Other names** a record might be filed under go in `aka`.
- **The Nesenoff male line are Levi'im.** The site marks them; mention it if
  you add a son in that line.
- **Every picture and paper is tied to a person** through `who`, so it opens
  from their profile. A group photograph lists everyone in it who is named.
- **Short title, descriptive caption.** Every album entry, on both sides of
  the family, has a title of a few words and a caption that describes the
  picture and says what it shows or proves.
- **Uncertainty shows on the site.** Anyone with `sure` set carries a dashed
  gold "Probable link" or "Open question" marker on their tree card, in the
  people list, in search and on their profile, with a line explaining it. Use
  it whenever a person or a link rests on a chart, a memory or a name match
  rather than a record.
- **People with no parents are fine.** A person you can name but cannot place
  is added with no `par` and `sure` "Open question". They appear in search
  and the people list, and in the tree on their own with their spouse.
- **Say only what is known.** If a photograph does not say who someone is,
  the caption says so. Do not tidy a gap into a guess.
- **Every picture carries a credit**, and Meyer Reshotko's address, phone and
  email stay off the site.
- **Pictures:** send the largest version that exists. Do not upscale a small
  one. Name files plainly and put them in `research/changes/pics/`.

## 5. After the owner says "apply the changes"

The computer session reads every file in `research/changes/`, applies it,
publishes, and moves the applied file into `research/changes/applied/` so
nothing is applied twice.

**Read `research/last-apply-report.md` before your next batch.** It says which
files were applied, what was held back and why, what conflicted with the
site, and answers to questions you asked. It is rewritten on every apply.
https://raw.githubusercontent.com/cgi-girls/family-history/main/research/last-apply-report.md

New people get their final id at that point: your `ref` with `n_` in front
on the Nesenoff & Weiss side (ref `cypra` becomes id `n_cypra`). Use the id
from `people-index.md` from then on.
The people index is rebuilt at the same time, so your next read is current.

## Seeing what the site shows

The live sites sit behind a PIN and are drawn in the browser, so you cannot fetch them. Read the snapshot instead: https://raw.githubusercontent.com/cgi-girls/family-history/main/research/site/README.md
It is rebuilt on every publish and lists, page by page, what a visitor sees: every person's card and profile, every picture with its caption and credit, the towns, stories, timeline and research pages, plus a page of automatic checks.
