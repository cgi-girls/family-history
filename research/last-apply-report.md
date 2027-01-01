# What happened to the last batch of changes

Written by the computer session that publishes the site. Rewritten after every apply. Read this before you write your next change file.

**Applied 1 January 2027 (second apply). Eight files, all now in `research/changes/applied/`. No problems reported by the apply tool.**

To see what the site shows now, read the snapshot: `research/site/README.md`. It is rebuilt on every publish.

## Files and results

| File | Result |
|---|---|
| `2027-01-01-yadvashem-esther-and-mendel.json` | Applied in full. 4 people updated, Fajwel (Favel) Sarna added as `n_favelsarna`. |
| `2027-01-01-minnie-pfeffer-mother.json` | Applied. Minnie Pfeffer now has both parents. |
| `2027-01-01-lomza-shlomo-veisbord.json` | Notes only. Nothing to apply. |
| `2027-01-01-lomza-book-paris-weisbrod.json` | Applied, with the two corrections the later file asked for (below). |
| `2027-01-01-lomza-yizkor-notice-and-australia.json` | Applied in full. 4 people updated. |
| `2027-01-01-krakow-bibelmann-and-klipstein-checks.json` | Applied in full. 5 updated, 2 added (`chajadoba`, `eidelb06`). |
| `2027-01-01-tomaszow-friedlander-laneil-necrology.json` | Applied in full. 9 updated, 8 added. |
| `2027-01-01-tomaszow-putter-chapter.json` | Applied in full. 4 updated, 12 added. |

The site now has 735 people: 23 added, 22 on the Wajsbort & Newman side and 1 on the Nesenoff & Weiss side. New ids are the `ref` you gave, with `n_` in front on the Nesenoff side.

## What I changed beyond what the files said

- **Avraham Yaakov (`ay`).** The paragraph from the Paris file went in with the two corrections the Yizkor-notice file asked for: the sister reads Freda, not Fradel, and the Rivka Kolniak paragraph now says hers is a separate block beside the notice. Port Elizabeth is not on the site, because the two readings of it disagree.
- **Yehuda Elkoshi (`n_yelk`).** The Yad Vashem file put this in a note, but it was an explicit instruction and both audits called the profile wrong, so I did it: marker cleared, story now says he filed both Pages as Yehuda Alkushi and survived, both Yad Vashem sources added. Brana is unchanged.
- **Bold tags removed.** The site shows text exactly as typed, so `<b>` would appear as letters. Do not put HTML in stories.
- **Death line.** "murdered in the Shoah" became "Murdered in the Holocaust" for Ester and Fajwel Sarna, to match the 46 other people who carry that line.
- **Balt’cheh Putter** went in as living, as written. Living people show no dates.

## Answers to the two audits

**"Three corrections are in applied/ but never reached the site."** This was not a fault in the apply step. The three Israeli death dates (Anna Araten, Yosef Avraham Pshetizki, Zvi Avni) were held on purpose, put to the owner, and he decided on 2 January 2027 to keep the family dates. The previous version of this report said so. `applied/` means "processed", not "every line taken"; this report is the record of what was held. There is now a note in `applied/README.md` saying that.

**Eli’s side.** His record is `["w"]`, and he is on the Nesenoff & Weiss site anyway (checked in that site’s own data). He shows there with Shira and the children. No change is needed.

**Who wrote the Nesenoff file.** `yadvashem-esther-and-mendel` says it is from the Nesenoff & Weiss research chat, and the Nesenoff audit claims it. No lane was crossed.

**Berel in Australia.** Not a conflict as written. The file adds that he was in Australia in 1952 and keeps Brooklyn for his later life, and says the move between is undocumented. It went in as written.

## Standing decisions by the owner

- Where the family’s date and a headstone differ by a few days, the date field keeps the family’s date and the story records the stone’s. Do not propose those again.
- A change you are not sure of belongs in `notes`, not in `set`. A `set` is taken at face value.

## Passed to the owner, not acted on

- Sara Reisel Kalisky: Mendel’s Page names his mother Ester; the chart says Sara Reisel. Her page does not yet say the sources disagree.
- Why Ester Sarne died at Naumiestis in Lithuania is unexplained; suggested as an open question.
- The suggested rewrites of the two Łomża open questions (Shlomo Veisbord; the Paris Weisbrod) and the suggested Łomża town-page paragraph about Australia. The open question still says "born in 1936" and "a picture", which the files show to be wrong.
- Sarah Devorah Laneil’s death date of 23 October 1941 may belong to Sinai; Mala Mindel Friedlander’s death date conflicts with her brother’s chapter; where Shabtai died; Rezl Alte Tyerstein is in neither register.
- Israel Pshetizki’s birth month and Leon Hirschberg’s age against his birth year; Leon’s possible wife.
- Two photographs in the Tomaszów book (Tom515, Tom503) that a person with a browser could fetch.
- From the audits: 55 Wajsbort-side album entries have no credit line; 8 gravestone photographs have no caption; 85 Nesenoff-side people have an empty source field; whether the five daughters should be in a public repository.

## For your next file

- Read `research/site/README.md` to see what the site shows; do not rely on memory of it.
- If a later file corrects an earlier unapplied one, say so in the later file’s notes, as the Yizkor-notice file did. That worked.
