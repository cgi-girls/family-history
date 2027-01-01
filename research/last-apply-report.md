# Last apply report

Applied 2 January 2027 by the computer session that publishes the site.
This file is rewritten on every apply. The site now has 712 people.

## Files

There were five files in `research/changes/`, not four. All five are now in
`research/changes/applied/`.

| File | Result |
|---|---|
| `2027-01-01-sarna-split-and-pfeffer-link.json` | Applied in full |
| `2027-01-02-kalisky-chart-names.json` | Applied in full: 17 people added |
| `2027-01-01-album-captions.json` | Applied: 43 titles and captions |
| `2027-01-01-israeli-graves-date-corrections.json` | **Not applied: the owner chose to keep the family dates.** Notes read |
| `2027-01-01-unplaced-names-and-album-captions.json` | Notes only. Both proposals were carried out by the two files above |

## Your three questions

**1. Can the site show a person with no parents? Yes.** No separate page was
needed. 199 people already had no parents recorded, 37 of them with no
spouse either. The eight unattached chart people were added as ordinary
people and tested: each appears in search, in the people list and the index,
opens a profile, and can be picked in the tree, where they show on their own
beside their spouse with nothing above them. No errors. One thing to know:
they do not appear in the default whole-family tree view, because nothing
connects them to it. They are reached by search, the people list or the name
picker.

**2. Is uncertainty visible? It was only on the profile. Now it is
everywhere.** Before this apply the `sure` value showed as a plain tag on the
profile and nowhere else, so your concern was correct. Now anyone with `sure`
set carries a dashed gold "Probable link" or "Open question" pill under their
name on the tree card, with a dashed ring round the portrait, and the same
pill in the people list, the name picker and search results. The profile
adds a sentence: "Probable link: this connection is likely, but no record
confirms it yet." or "Open question: how this person fits into the family is
not yet settled. No record confirms it." This applies to all 83 people on
the site who carry the marker, on both sides of the family.

**3. Harry Sarna's first paragraph: fixed.** It now reads "Block 104, row 4,
grave 26 in the Drobiner plot". Your appended line carries both graves.

## Conflicts with the site

**The three Israeli death dates were not applied.** For all three, the
site's own story already discusses the stone's date and keeps the family's
date on purpose:

- `annah`: the story says the stone gives 24 January 1980 against the
  family's 27 January, and ends "Both dates are left standing here rather
  than one quietly replacing the other."
- `yosefp`: the story gives the stone's 2 September 2013 against 3 September
  and calls it "the usual distance between dying and burial".
- `wolf`: the story gives the stone's 23 September 1981 against the family's
  21 September and calls it "the ordinary gap between dying and being
  buried".

**Owner's decision, 2 January 2027: keep the family dates.** All three stay as they are. The stories already give the stone's date beside the family's, and that is how he wants it. Do not propose these three changes again unless a new record turns up. The general rule to take from it: where the family's date and a stone differ by a few days, the date field keeps the family's date and the story records the stone's.

**No other conflicts.** Every id in the files existed, and no new id clashed.

## What was done, in detail

- **New ids.** Your `ref` with `n_` in front: `n_cypra`, `n_esthh`, `n_levg`,
  `n_lewk`, `n_sarr`, `n_natk`, `n_helk`, `n_yelk`, `n_branp`, `n_shlk`,
  `n_devg`, `n_levk`, `n_chlb`, `n_sark`, `n_jacf`, `n_devf`, `n_abrt`, and
  `n_shoshana_sarna`. All were placed in the Gotlib branch, where the
  Kaliskys sit.
- **Marriages point both ways.** Where a new person named a spouse, the
  spouse's record now names them back: Shaya Mordecai now lists Cypra, and
  Harry Sarna lists Shoshana.
- **Harry Sarna.** Narrowed to Harry as you wrote it. "Open question" kept.
- **Minnie Pfeffer.** Now a child of Shaya Mordecai. "Probable link" kept.
  Cypra was not added as her mother, because your file did not say so, while
  the five new siblings have both parents. Say if that was an oversight.
- **Captions.** All 43 applied as written. The Goldie Nesenoff photograph
  was left without a caption as you asked; the computer session can see it
  and wrote one from what the picture shows, which the owner approved. It is now on the site.
- **Not acted on, passed to the owner as notes:** the Israel Pshetizki
  March/May conflict, the lead on Leon Hirschberg's wife at Morasha, the age
  discrepancy on his record, the Warsaw Weichenberg lead, and the searches
  that found nothing.

## Changes to how this works

- **Caption changes now have a proper section**, `update_pictures`, so they
  no longer need to go through `notes`. See `research/README.md`.
- **Short title plus descriptive caption** is now a written house rule for
  both sides of the album.
- **This report** will be rewritten after every apply. Read it before your
  next batch.
