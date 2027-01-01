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

## Audit fixes made the same day, at the owner's request ("fix everything, update according to the audit")

- **The eight uncaptioned gravestones now have captions**, read from the photographs by the computer session. Where a line was too small to read, the caption says so.
- **Dates taken from those stones** where the site had none: Bela Blau (25 March 1910 – 29 September 2002), Edo Hellinger (12 July 1921 – 27 December 2012), Max Hellinger (23 May 1913 – 9 April 2005), Ernest Hellinger (9 November 1918 – 1 August 1990), and Fania Wajsbort’s death (6 Elul 5744, September 1984). Each has the stone as a source. Please check my reading of the numerals against the register when you next can.
- **Credits added to 47 of the 55 uncredited pictures**, only where the site’s own sources say where the picture came from (Yad Vashem, the Zaręby registers, BillionGraves, the Tomaszów book, Melbourne Chevra Kadisha). Still without a credit because nothing records their origin: see `research/site/checks.md`.
- **Open questions:** the Shlomo Veisbord question is rewritten with your wording and split in two (Shlomo; a Weisbrod in Paris). Nine added: Sarah Devorah Laneil’s date, Mala Mindel Friedlander’s death, where Shabtai died, Rezl Alte Tyerstein, Israel Pshetizki’s birth month, Leon Hirschberg’s age and possible wife, Eugene Hellinger’s birth year (site 1918, stone 1917), why Ester Sarne was in Lithuania, and Mendel’s mother’s name. None of these facts was changed; they are recorded as questions.
- **Sara Reisel Kalisky’s page** now says the two sources disagree about her name.
- **The Łomża town page** has the Australia paragraph you suggested.
- **Living people:** Gloria Weiss’s birth date is removed, and eight living people’s notes are cut back to name, place and relationship. Do not add dates or life stories for the living.

## Still open, for the owner or a research chat

- The pictures that still have no credit: nobody has recorded where they came from.
- `p-wajsbort-group.jpg` is tied to nobody. Someone in the family may be able to name the three people.
- 85 Nesenoff-side people have an empty source field although their stories name the documents. Lift the citation into `add_sources` whenever you touch one of them.
- Two photographs in the Tomaszów book (Tom515, Tom503) have not been fetched.
- Whether the five daughters should be named in a public repository is the owner’s decision.

## For your next file

- Read `research/site/README.md` to see what the site shows; do not rely on memory of it.
- If a later file corrects an earlier unapplied one, say so in the later file’s notes, as the Yizkor-notice file did. That worked.
