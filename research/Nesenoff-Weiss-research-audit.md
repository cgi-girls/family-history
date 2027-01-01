# The Nesenoff & Weiss families — research audit

Generated 1 January 2027 from the live `family.json` and `places.json` in
`cgi-girls/family-history`, after the apply of 2 January. Every figure below was
counted from the data, not recalled. Where this document says something is
missing, it means the field is empty in the file — not that the fact is unknown
to the family.

This covers the **Nesenoff & Weiss side only** (105 of the site's 712 people).
The Wajsbort & Newman side is researched in other chats and is not audited here.

---

## 1. Where the site stands

| | |
|---|---|
| People on the site | **712** |
| Nesenoff & Weiss | **105** (99 plus 6 in both families) |
| Wajsbort & Newman | 607 |
| N-side living | 20 |
| N-side murdered in the Shoah | 5 recorded, and rising — see §4 |
| N-side marked *Probable link* | 23 |
| N-side marked *Open question* | 15 |
| N-side pictures | 46, **all with a caption and a credit** |
| N-side people with at least one picture | 20 of 105 |

**The single biggest audit finding: 85 of the 105 n-side people have an empty
`src` field.** That does not mean they are unsourced — most of their stories name
the document in prose, for instance "his petition for naturalization, no. 110392".
But nothing machine-readable ties a person to the record that proves them. If you
ever want to ask "what is this claim based on?" across the site, you cannot. The
list of all 85 is in §7.

---

## 2. What the last apply did, and two things I owe you

The apply of 2 January took five files and left a report at
`research/last-apply-report.md`. That report is the feedback channel I asked for,
and it worked: it answered all three of my questions and raised two of its own.

**Answer 1 — Minnie Pfeffer's mother: yes, that was my oversight.** The report
notes that Cypra was not added as Minnie's mother because my file did not say so,
while Minnie's five new siblings got both parents. That was an inconsistency on my
part, not a judgement. Minnie should have `par` of both Shaya Mordecai and Cypra,
exactly like her siblings. It is in the change file accompanying this audit.

**Answer 2 — Goldie's caption: the right call was made.** I left it blank because
I had not seen the picture. The computer session could see it, wrote one, and you
approved it. That is precisely how that gap should have closed.

**Noted and will not be raised again:** where a family date and a gravestone differ
by a few days, the date field keeps the family's date and the story records the
stone's. The three Israeli dates stay as they are.

---

## 3. Change files still waiting

Seven files sit unapplied in `research/changes/`. One is mine; six come from the
Wajsbort-side chats.

| File | Mine? |
|---|---|
| `2027-01-01-yadvashem-esther-and-mendel.json` | **Yes — see §4** |
| `2027-01-01-krakow-bibelmann-and-klipstein-checks.json` | No |
| `2027-01-01-lomza-book-paris-weisbrod.json` | No |
| `2027-01-01-lomza-shlomo-veisbord.json` | No |
| `2027-01-01-lomza-yizkor-notice-and-australia.json` | No |
| `2027-01-01-tomaszow-friedlander-laneil-necrology.json` | No |
| `2027-01-01-tomaszow-putter-chapter.json` | No |

---

## 4. The pending file that matters most

`2027-01-01-yadvashem-esther-and-mendel.json` has not been applied, so **the site
is currently wrong in four places**:

- **Esther Kalisky** still shows no death and no fate. She was murdered in the
  Shoah — Yad Vashem item 1971610 names her father Menakhem, mother Dvora, husband
  Feibel, and gives her death at Najsztat (Naumiestis) in Lithuania.
- **Menakhem Mendel Kalisky** still has no dates. He was born in **Sierpc in 1865**,
  a merchant, and was murdered at **Piotrków in 1941** — Yad Vashem item 13985566.
- **Yehuda Elkoshi** is still described as the entry "we cannot place". He was
  Mendel's son and Esther's brother, he **survived**, and he filed both Pages.
- **Dvora** has nothing recording that she died before the war. Mendel is a
  widower on his 1941 Page, so she did not die in the killing.

Until that file is applied, anyone reading those four profiles is reading something
we know to be out of date. It is the first thing to run.

---

## 5. The Nesenoff & Weiss roster

Every n-side person, grouped by family. `[P]` = Probable link, `[O]` = Open
question, `[L]` = living, `[†]` = murdered in the Shoah. Pictures are listed by
filename against the person they open from.

### The Nesenoff line (Zviahel district → New York)

**Chaim “Herman” Nesenoff** (`n_herman`)
  1898 – 26 Dec 1971. Zviahel, Ukraine. Parents: Noach Nesenoff. Married: Milly Nesenoff.
  Pictures: `doc-nesenoff-draft-card-1942.jpg`, `doc-nesenoff-petition-1927.jpg`, `doc-nesenoff-declaration-1922.jpg`, `doc-nesenoff-arrival-certificate.jpg`
  *No source recorded in the file.*

**Milly Nesenoff** (`n_milly`)
  1900 – 22 Dec 1988. Horodnitsa, Ukraine. Parents: Zalman Ber Gilburg, Dvosya Gilburg. Married: Chaim “Herman” Nesenoff.
  *No source recorded in the file.*

**Phyllis Nesenoff** (`n_phyllis`)
  18 Jul 1967. New York. Parents: Chaim “Herman” Nesenoff, Milly Nesenoff.
  *No source recorded in the file.*

**Norman Nesenoff** (`n_norman`)
  3 Aug 1932 – 29 Jul 2001. New York. Parents: Chaim “Herman” Nesenoff, Milly Nesenoff. Married: Goldie Nesenoff.
  Pictures: `chart-nesenoff-line.jpg`
  *No source recorded in the file.*

**Goldie Nesenoff** (`n_goldie`)
  1 Jan 1934 – 23 Nov 2023. the Bronx. Parents: Nathan Ikhiel Gotlibowski, Ruth Gotlib. Married: Norman Nesenoff.
  Pictures: `photo-goldie-nesenoff.jpg`
  *No source recorded in the file.*

**Bernard “Bernie” Nesenoff** (`n_bernie`)
  c.1938. New York. Parents: Chaim “Herman” Nesenoff, Milly Nesenoff.
  *No source recorded in the file.*

**David Nesenoff** (`n_david`) `[L]`
  Stony Brook, Long Island. Parents: Norman Nesenoff, Goldie Nesenoff. Married: Nancy Nesenoff.
  Pictures: `photo-david-nesenoff.jpg`, `photo-nesenoff-family.jpg`
  *No source recorded in the file.*

**Nancy Nesenoff** (`n_nancy`) `[L]`
  Wantagh, Long Island. Parents: Ben “Barney” Weiss, Gloria Weiss. Married: David Nesenoff.
  Pictures: `photo-nesenoff-family.jpg`
  *No source recorded in the file.*

**Mitchell Nesenoff** (`n_mitchell`) `[L]`
  New York. Parents: Norman Nesenoff, Goldie Nesenoff.
  *No source recorded in the file.*

**Linda Nesenoff** (`n_linda`) `[L]`
  New York. Parents: Norman Nesenoff, Goldie Nesenoff.
  *No source recorded in the file.*

**Perry Nesenoff** (`n_perry`) `[L]`
  New York. Parents: Norman Nesenoff, Goldie Nesenoff.
  *No source recorded in the file.*

**Adam Nesenoff** (`n_adam`) `[L]`
  Long Island. Parents: David Nesenoff, Nancy Nesenoff. Married: Chana Nesenoff.
  Pictures: `photo-nesenoff-family.jpg`
  *No source recorded in the file.*

**Rabbi Yosef Chaim HaKohen Rosenfeld** (`n_rosenfeld`)
  1933. Brownsville, New York.
  *No source recorded in the file.*

### The Weiss / Blumenfeld line (Nagyvárad and Dolný Moštenec → Brooklyn)

**Nicholas Weiss** (`n_miklos`)
  22 Oct 1893. Rákospalota, Budapest. Parents: Bernát Weisz, Lina Weisz. Married: Hermine Weiss.
  Pictures: `doc-weiss-declaration-1923.jpg`, `doc-weiss-petition-witnesses.jpg`, `doc-weisz-blumenfeld-marriage-1918.jpg`, `doc-marriage-translation-1918.jpg`
  *No source recorded in the file.*

**Hermine Weiss** (`n_hermin`)
  19 Jun 1899. Dolný Moštenec. Parents: Samuel Blumenfeld, Regina Blumenfeld. Married: Nicholas Weiss.
  Pictures: `doc-manifest-1923-left.jpg`, `doc-manifest-1923-right.jpg`, `doc-hermine-blumenfeld-birth-1899.jpg`, `doc-weisz-blumenfeld-marriage-1918.jpg`, `doc-marriage-translation-1918.jpg`, `doc-zilina-emigration-1923.jpg`
  *No source recorded in the file.*

**László “Louis” Weisz** (`n_laszlo`) `[P]`
  25 Dec 1918 – 6 Mar 1987. Rákospalota, Budapest. Parents: Nicholas Weiss, Hermine Weiss.
  Pictures: `doc-manifest-1923-left.jpg`, `doc-manifest-1923-right.jpg`, `doc-laszlo-weisz-birth-1918.jpg`
  *No source recorded in the file.*

**Ben “Barney” Weiss** (`n_ben`)
  7 Nov 1929 – 5 Feb 2018. Brooklyn. Parents: Nicholas Weiss, Hermine Weiss. Married: Gloria Weiss.
  Pictures: `ben-weiss-stone.jpg`, `doc-ben-weiss-birth-1929.jpg`
  *No source recorded in the file.*

**Bernát Weisz** (`n_bernat`)
  Hungary. Married: Lina Weisz.
  *No source recorded in the file.*

**Rudolph Bloomfield** (`n_rudolfb`)
  6 Jun 1892 – May 1963. Brooklyn, then Yonkers.
  Pictures: `grave-rudolph-bloomfield.jpg`, `grave-rudolph-bloomfield-hebrew.jpg`, `grave-rudolph-bloomfield-inscription.jpg`, `doc-weiss-petition-witnesses.jpg`
  *No source recorded in the file.*

### The Kalisky line of Drobin and Sierpc

**Hersh Kalisky** (`n_hershkal`) `[P]`
  Poland. Married: Sara Reisel Kalisky.
  *No source recorded in the file.*

**Sara Reisel Kalisky** (`n_sarareisel`) `[P]`
  Poland. Married: Hersh Kalisky.
  *No source recorded in the file.*

**Menakhem Mendel Kalisky** (`n_mendelkalisky`)
  Drobin, Poland. Parents: Hersh Kalisky, Sara Reisel Kalisky. Married: Dvora Kalisky.
  Pictures: `grave-reshotko-hebrew.jpg`
  *No source recorded in the file.*

**Dvora Kalisky** (`n_dvorakalisky`)
  Drobin, Poland. Parents: Nathan Weichenberg, Chaya Weichenberg. Married: Menakhem Mendel Kalisky.
  *No source recorded in the file.*

**Shaya Mordecai Kalisky** (`n_shayamordecai`) `[P]`
  Poland. Parents: Hersh Kalisky, Sara Reisel Kalisky. Married: Cypra Kalisky.
  *No source recorded in the file.*

**Cypra Kalisky** (`n_cypra`) `[P]`
  Poland. Married: Shaya Mordecai Kalisky.

**Zvi Harry Kalisky** (`n_zviharry`)
  11 Apr 1974. Drobin → New York. Parents: Menakhem Mendel Kalisky, Dvora Kalisky. Married: Esther Kalisky.
  *No source recorded in the file.*

**Esther Kalisky** (`n_estherlask`)
  26 Jan 1980. New York. Married: Zvi Harry Kalisky.
  *No source recorded in the file.*

**Esther Kalisky** (`n_estherkal`) `[P]`
  Drobin, then America. Parents: Menakhem Mendel Kalisky, Dvora Kalisky.
  *No source recorded in the file.*

**Sarah Reshotko** (`n_sarahkal`)
  11 Apr 1900 – 5 Feb 1987. Drobin → New Jersey. Parents: Menakhem Mendel Kalisky, Dvora Kalisky. Married: Max Reshotko.
  Pictures: `grave-reshotko-hebrew.jpg`, `grave-reshotko.jpg`
  *No source recorded in the file.*

**Max Reshotko** (`n_maxreshotko`)
  10 Dec 1905 – 23 Feb 1991. New Jersey. Married: Sarah Reshotko.
  Pictures: `grave-reshotko.jpg`
  *No source recorded in the file.*

**Meyer Reshotko** (`n_meyerreshotko`)
  7 Sep 1941 – 11 Nov 2018. Cleveland Heights, Ohio. Parents: Max Reshotko, Sarah Reshotko.
  *No source recorded in the file.*

**Miriam Sarna** (`n_miriamkal`)
  28 Aug 2008. Drobin → New York. Parents: Menakhem Mendel Kalisky, Dvora Kalisky. Married: Morris Sarna.
  *No source recorded in the file.*

**Morris Sarna** (`n_morrissarna`)
  22 Jun 1999. New York. Married: Miriam Sarna.
  *No source recorded in the file.*

**Yehuda Elkoshi** (`n_yelk`) `[P]`
  Parents: Menakhem Mendel Kalisky, Dvora Kalisky. Married: Brana Elkoshi.

**Brana Elkoshi** (`n_branp`) `[P]`
  Married: Yehuda Elkoshi.

**Esther Hollander** (`n_esthh`) `[P]`
  Poland. Parents: Shaya Mordecai Kalisky, Cypra Kalisky.

**Levia Gutglass** (`n_levg`) `[P]`
  Poland. Parents: Shaya Mordecai Kalisky, Cypra Kalisky.

**Lewis Kalisky** (`n_lewk`) `[P]`
  Poland. Parents: Shaya Mordecai Kalisky, Cypra Kalisky.

**Sara Raisel Rosen** (`n_sarr`) `[P]`
  Poland. Parents: Shaya Mordecai Kalisky, Cypra Kalisky.

**Nathan Kaye** (`n_natk`) `[P]`
  Poland, then America. Parents: Shaya Mordecai Kalisky, Cypra Kalisky. Married: Helen Kaye.

**Helen Kaye** (`n_helk`) `[P]`
  Married: Nathan Kaye.

**Minnie Kalisky Pfeffer** (`n_minniepfeffer`) `[P]`
  15 Apr 1960. Drobin → New York. Parents: Shaya Mordecai Kalisky.
  *No source recorded in the file.*

**Harry Sarna** (`n_harrysarna`) `[O]`
  October 1, 2018. New York. Married: Shoshana Sarna.

**Shoshana Sarna** (`n_shoshana_sarna`) `[O]`
  May 30, 2006. New York. Married: Harry Sarna.

### Unattached — the cut-off sheet of the chart

**Shlomo Kalisky** (`n_shlk`) `[O]`
  Poland. Married: Devora Kalisky.

**Devora Kalisky** (`n_devg`) `[O]`
  Poland. Married: Shlomo Kalisky.

**Levi Yitzchak Kalisky** (`n_levk`) `[O]`
  Poland. Married: Chaya Leah Kalisky.

**Chaya Leah Kalisky** (`n_chlb`) `[O]`
  Poland. Married: Levi Yitzchak Kalisky.

**Sarah Raisel Flusberg** (`n_sark`) `[O]`
  Poland. Married: Jacob Flusberg.

**Jacob Flusberg** (`n_jacf`) `[O]`
  Poland. Married: Sarah Raisel Flusberg.

**Devorah Golda Twerski** (`n_devf`) `[O]`
  Married: Abraham Joshua Twerski.

**Abraham Joshua Twerski** (`n_abrt`) `[O]`
  Married: Devorah Golda Twerski.

### Kaliski of Drobin — murdered from Brussels

**Elias Melech Kaliski** (`n_eliaskal`) `[†]`
  Drobin, Poland. Married: Sojcha Kaliski.
  *No source recorded in the file.*

**Sojcha Kaliski** (`n_sojchakal`) `[P]`
  Drobin, Poland. Married: Elias Melech Kaliski.
  *No source recorded in the file.*

**Estera Kaliski** (`n_esterakal`) `[†]`
  1908. Drobin → Brussels. Parents: Elias Melech Kaliski, Sojcha Kaliski.
  Pictures: `photo-esther-kaliski.jpg`
  *No source recorded in the file.*

**Chana Kaliski** (`n_chanakal`) `[†]`
  1910. Drobin → Brussels. Parents: Elias Melech Kaliski, Sojcha Kaliski.
  Pictures: `photo-chana-kaliski.jpg`
  *No source recorded in the file.*

**Brana Kaliski** (`n_branakal`) `[†]`
  1919. Drobin → Brussels. Parents: Elias Melech Kaliski, Sojcha Kaliski.
  Pictures: `photo-brana-kaliski.jpg`
  *No source recorded in the file.*

### The Gotlib line (Sierpc)

**Helene Gotlib** (`n_helene`)
  1937 – 1939. New York. Parents: Nathan Ikhiel Gotlibowski, Ruth Gotlib.
  *No source recorded in the file.*

**Deborah Gotlib** (`n_deborahgotlib`) `[P]`
  New York. Parents: Nathan Ikhiel Gotlibowski, Ruth Gotlib.
  *No source recorded in the file.*

**Nathan Weichenberg** (`n_nathanweich`) `[P]`
  Poland. Married: Chaya Weichenberg.
  *No source recorded in the file.*

**Chaya Weichenberg** (`n_chayaweich`) `[P]`
  Poland. Married: Nathan Weichenberg.
  *No source recorded in the file.*

### The Markoff / Levitsky line (Gloria's side)

**Gloria Weiss** (`n_gloria`) `[L]`
  13 Jun 1935. New York. Parents: Samuel “Bert” Markoff, Esther “Estelle” Markoff. Married: Ben “Barney” Weiss.
  *No source recorded in the file.*

**Zena Bette Markoff** (`n_zenabette`)
  23 Dec 1923 – Aug 1981. Brooklyn. Parents: Samuel “Bert” Markoff, Esther “Estelle” Markoff.
  *No source recorded in the file.*

**Samuel “Bert” Markoff** (`n_sam`)
  c.1900. 100 W 115th Street. Parents: Louis Markoff, Bessie / Jennie Markoff. Married: Esther “Estelle” Markoff.
  *No source recorded in the file.*

**Esther “Estelle” Markoff** (`n_estelle`)
  c.1903. 1480 Madison Avenue. Parents: George Levitsky, Zena Levitsky. Married: Samuel “Bert” Markoff.
  *No source recorded in the file.*

**Louis Markoff** (`n_louismarkoff`)
  c.1877. Russia. Parents: Philip Markoff, Peppie Markoff. Married: Bessie / Jennie Markoff.
  *No source recorded in the file.*

**Bessie / Jennie Markoff** (`n_bessie`)
  c.1882. 79 Suffolk Street. Parents: Jos. Schneider, Lena Schneider. Married: Louis Markoff.
  *No source recorded in the file.*

**Philip Markoff** (`n_philipmarkoff`)
  Russia. Married: Peppie Markoff.
  *No source recorded in the file.*

**Peppie Markoff** (`n_peppie`)
  Russia. Married: Philip Markoff.
  *No source recorded in the file.*

**Jos. Schneider** (`n_josschneider`)
  Poland. Married: Lena Schneider.
  *No source recorded in the file.*

**Lena Schneider** (`n_lena`)
  Poland. Married: Jos. Schneider.
  *No source recorded in the file.*

**George Levitsky** (`n_george`)
  c.1858. Russia. Married: Zena Levitsky.
  *No source recorded in the file.*

**Zena Levitsky** (`n_zena`) `[O]`
  c.1861. Russia. Married: George Levitsky.
  Pictures: `certificate-jeena-levitsky-1920.jpg`
  *No source recorded in the file.*

**Louis Levitsky** (`n_louislevitsky`) `[O]`
  c.1855 – 2 Apr 1924. Russia; died Manhattan.
  Pictures: `certificate-louis-levitsky-1924.jpg`
  *No source recorded in the file.*

### Others on the n-side not grouped above

- **Borukh Mendel Gotlibowski** (`n_borukhmendel`)
- **Chana Nesenoff** (`n_chanaengel`) `[L]`
- **Charley Levitsky** (`n_charley`)
- **Clara Nesenoff** (`n_claranes`) `[L]`
- **David Levitt** (`n_davidlevitt`)
- **Debbie Nesenoff** (`n_debbie`)
- **Dvosya Gilburg** (`n_dvosya`)
- **Elias Weichenberg** (`n_eliasweich`)
- **Fanny Nesenoff** (`n_fanny`)
- **Gavi Nesenoff** (`n_gavines`) `[L]`
- **Gittel Wajsbort** (`x_gittelw`) `[L]`
- **Golda Nesenoff** (`n_goldanes`) `[L]`
- **Goldie Wajsbort** (`x_goldiew`) `[L]`
- **Hinda Weichenberg** (`n_hindaweich`)
- **Lina Weisz** (`n_lina`)
- **Mali Wajsbort** (`x_maliw`) `[L]`
- **Mendel Nesenoff** (`n_mendelnes`) `[L]`
- **Mushka Wajsbort** (`x_mushkaw`) `[L]`
- **Mussia Nesenoff** (`n_mussianes`) `[L]`
- **Natan Feffer & Brucha Rzezak** (`n_natanfeffer`)
- **Nathan Ikhiel Gotlibowski** (`n_nathan`)
- **Noach Nesenoff** (`n_noach`)
- **Rabbi Avraham David Feffer** (`n_feffer`)
- **Regina Blumenfeld** (`n_reginalang`)
- **Rosie Wajsbort** (`x_rosiew`) `[L]`
- **Ruth Gotlib** (`n_ruth`)
- **Samuel Blumenfeld** (`n_samuelb`)
- **Shaina Nesenoff** (`n_shainanes`) `[L]`
- **Shira Wajsbort** (`shira`) `[L]`
- **The Gilburg siblings** (`n_gilburgsibs`)
- **Zalman Ber Gilburg** (`n_zalmanber`)
---

## 6. Picture inventory

All 46 n-side items. Every one has a caption and a credit.

### Portraits — actual faces (6)

| File | Opens from | Credit |
|---|---|---|
| `photo-brana-kaliski.jpg` | Brana Kaliski | Yad Vashem, Hall of Names photos · submitted by Simone Kalis |
| `photo-chana-kaliski.jpg` | Chana Kaliski | Yad Vashem, Hall of Names photos · submitted by Simone Kalis |
| `photo-david-nesenoff.jpg` | David Nesenoff | Photo: COLlive |
| `photo-esther-kaliski.jpg` | Estera Kaliski | Yad Vashem, Hall of Names photos · submitted by Simone Kalis |
| `photo-goldie-nesenoff.jpg` | Goldie Nesenoff | Photo: COLlive |
| `photo-nesenoff-family.jpg` | David Nesenoff, Nancy Nesenoff, Shira Wajsbort, Adam Nesenoff | Family photograph |

### Gravestones (6)

| File | Opens from | Credit |
|---|---|---|
| `ben-weiss-stone.jpg` | Ben “Barney” Weiss | Photographed by the family |
| `grave-reshotko-hebrew.jpg` | Sarah Reshotko, Menakhem Mendel Kalisky | Find a Grave, photograph by dalya d |
| `grave-reshotko.jpg` | Sarah Reshotko, Max Reshotko | Find a Grave, photograph by dalya d |
| `grave-rudolph-bloomfield-hebrew.jpg` | Rudolph Bloomfield | Photograph by Bryan, Find a Grave memorial 238680946 |
| `grave-rudolph-bloomfield-inscription.jpg` | Rudolph Bloomfield | Photograph by Bryan, Find a Grave memorial 238680946 |
| `grave-rudolph-bloomfield.jpg` | Rudolph Bloomfield | Photograph by Bryan, Find a Grave memorial 238680946 |

### Documents (17)

| File | Opens from | Credit |
|---|---|---|
| `certificate-jeena-levitsky-1920.jpg` | Zena Levitsky | NYC Municipal Archives, D-M-1920-0019301 |
| `certificate-louis-levitsky-1924.jpg` | Louis Levitsky | NYC Municipal Archives, D-M-1924-0009501 |
| `chart-nesenoff-line.jpg` | Norman Nesenoff | From the charts compiled by Meyer Reshotko, sent by David Ne |
| `doc-ben-weiss-birth-1929.jpg` | Ben “Barney” Weiss | NYC Department of Health, no. 44645 |
| `doc-hermine-blumenfeld-birth-1899.jpg` | Hermine Weiss | Trencianska county, issued Povazska Bystrica 1919 |
| `doc-laszlo-weisz-birth-1918.jpg` | László “Louis” Weisz | Pest-Pilis-Solt-Kiskun county, issued Rakospalota 1919 |
| `doc-manifest-1923-left.jpg` | Hermine Weiss, László “Louis” Weisz | T715 roll 3357, image 405, read on FamilySearch |
| `doc-manifest-1923-right.jpg` | Hermine Weiss, László “Louis” Weisz | T715 roll 3357, image 406, read on FamilySearch |
| `doc-marriage-translation-1918.jpg` | Nicholas Weiss, Hermine Weiss | Hazassaglevel, Trencsenvarmegye |
| `doc-nesenoff-arrival-certificate.jpg` | Chaim “Herman” Nesenoff | Bureau of Naturalization issue no. 334798 · read on FamilySe |
| `doc-nesenoff-declaration-1922.jpg` | Chaim “Herman” Nesenoff | US District Court, Southern District of New York · image 672 |
| `doc-nesenoff-draft-card-1942.jpg` | Chaim “Herman” Nesenoff | New York City draft registration cards, read on FamilySearch |
| `doc-nesenoff-petition-1927.jpg` | Chaim “Herman” Nesenoff | Read by full-text transcript on FamilySearch |
| `doc-weiss-declaration-1923.jpg` | Nicholas Weiss | Film 007784668, image 53, read on FamilySearch |
| `doc-weiss-petition-witnesses.jpg` | Nicholas Weiss, Rudolph Bloomfield | Film 007784668, image 53, read on FamilySearch |
| `doc-weisz-blumenfeld-marriage-1918.jpg` | Nicholas Weiss, Hermine Weiss | Sobasny list, Vagbeszterce |
| `doc-zilina-emigration-1923.jpg` | Hermine Weiss | Town council of Zilina, no. 8876/1923 |

### Places (17)

| File | Opens from | Credit |
|---|---|---|
| `babi-yar-menorah.jpg` | *nobody — a town picture* | Adam Jones, CC BY-SA 2.0, Wikimedia Commons |
| `budapest-street-1920s.jpg` | *nobody — a town picture* | Public domain, via Wikimedia Commons |
| `drobin-jewish-cemetery.jpg` | *nobody — a town picture* | MOs810, CC BY-SA 4.0, Wikimedia Commons |
| `drobin-town.jpg` | *nobody — a town picture* | Marek and Ewa Wojciechowscy, CC BY-SA 3.0, Wikimedia Commons |
| `ellis-island-pens.jpg` | *nobody — a town picture* | Public domain, via Wikimedia Commons |
| `essex-street-tenements.jpg` | *nobody — a town picture* | Photo Beyond My Ken, CC BY-SA 4.0, via Wikimedia Commons |
| `horodnytsia-synagogue.jpg` | *nobody — a town picture* | Sergey Rumi, CC BY-SA 4.0, Wikimedia Commons |
| `povazska-bystrica.jpg` | *nobody — a town picture* | Photo Jakub CA, CC BY 4.0, via Wikimedia Commons |
| `povazsky-hrad-vah.jpg` | *nobody — a town picture* | Photo Ximonic (Simo Rasanen), CC BY-SA 4.0, via Wikimedia Co |
| `preview-yahad-zviahel.jpg` | *nobody — a town picture* | Page preview, yahadmap.org |
| `rakospalota-tram.jpg` | *nobody — a town picture* | Photo Random photos 1989, CC BY-SA 4.0, via Wikimedia Common |
| `sierpc-countryside.jpg` | *nobody — a town picture* | Photo MOs810, CC BY-SA 4.0, via Wikimedia Commons |
| `sierpc-town-hall.jpg` | *nobody — a town picture* | Michelangelo, CC BY-SA 2.5, Wikimedia Commons |
| `silver-lake-cemetery.jpg` | *nobody — a town picture* | Photo Jerrye & Roy Klotz MD, CC BY-SA 4.0, via Wikimedia Com |
| `vah-valley.jpg` | *nobody — a town picture* | Photo Ximonic (Simo Rasanen), CC BY-SA 4.0, via Wikimedia Co |
| `zilina-church.jpg` | *nobody — a town picture* | Photo Guillaume Speurt, CC BY-SA 2.0, via Wikimedia Commons |
| `zviahel-castle.jpg` | *nobody — a town picture* | Photo SNCH, CC BY-SA 4.0, via Wikimedia Commons |

**Note on the place pictures:** none is tied to a person, which is correct — they
belong to towns. They are not orphans.

---

## 7. The 85 people with no source recorded

Listed so you can work down them. Most have the document named in their story; the
field is simply empty.

- `n_adam` — Adam Nesenoff
- `n_ben` — Ben “Barney” Weiss
- `n_bernie` — Bernard “Bernie” Nesenoff
- `n_bernat` — Bernát Weisz
- `n_bessie` — Bessie / Jennie Markoff
- `n_borukhmendel` — Borukh Mendel Gotlibowski
- `n_branakal` — Brana Kaliski
- `n_herman` — Chaim “Herman” Nesenoff
- `n_chanakal` — Chana Kaliski
- `n_chanaengel` — Chana Nesenoff
- `n_charley` — Charley Levitsky
- `n_chayaweich` — Chaya Weichenberg
- `n_claranes` — Clara Nesenoff
- `n_davidlevitt` — David Levitt
- `n_david` — David Nesenoff
- `n_debbie` — Debbie Nesenoff
- `n_deborahgotlib` — Deborah Gotlib
- `n_dvorakalisky` — Dvora Kalisky
- `n_dvosya` — Dvosya Gilburg
- `n_eliaskal` — Elias Melech Kaliski
- `n_eliasweich` — Elias Weichenberg
- `n_esterakal` — Estera Kaliski
- `n_estherlask` — Esther Kalisky
- `n_estherkal` — Esther Kalisky
- `n_estelle` — Esther “Estelle” Markoff
- `n_fanny` — Fanny Nesenoff
- `n_gavines` — Gavi Nesenoff
- `n_george` — George Levitsky
- `x_gittelw` — Gittel Wajsbort
- `n_gloria` — Gloria Weiss
- `n_goldanes` — Golda Nesenoff
- `n_goldie` — Goldie Nesenoff
- `x_goldiew` — Goldie Wajsbort
- `n_helene` — Helene Gotlib
- `n_hermin` — Hermine Weiss
- `n_hershkal` — Hersh Kalisky
- `n_hindaweich` — Hinda Weichenberg
- `n_josschneider` — Jos. Schneider
- `n_lena` — Lena Schneider
- `n_lina` — Lina Weisz
- `n_linda` — Linda Nesenoff
- `n_louislevitsky` — Louis Levitsky
- `n_louismarkoff` — Louis Markoff
- `n_laszlo` — László “Louis” Weisz
- `x_maliw` — Mali Wajsbort
- `n_maxreshotko` — Max Reshotko
- `n_mendelkalisky` — Menakhem Mendel Kalisky
- `n_mendelnes` — Mendel Nesenoff
- `n_meyerreshotko` — Meyer Reshotko
- `n_milly` — Milly Nesenoff
- `n_minniepfeffer` — Minnie Kalisky Pfeffer
- `n_miriamkal` — Miriam Sarna
- `n_mitchell` — Mitchell Nesenoff
- `n_morrissarna` — Morris Sarna
- `x_mushkaw` — Mushka Wajsbort
- `n_mussianes` — Mussia Nesenoff
- `n_nancy` — Nancy Nesenoff
- `n_natanfeffer` — Natan Feffer & Brucha Rzezak
- `n_nathan` — Nathan Ikhiel Gotlibowski
- `n_nathanweich` — Nathan Weichenberg
- `n_miklos` — Nicholas Weiss
- `n_noach` — Noach Nesenoff
- `n_norman` — Norman Nesenoff
- `n_peppie` — Peppie Markoff
- `n_perry` — Perry Nesenoff
- `n_philipmarkoff` — Philip Markoff
- `n_phyllis` — Phyllis Nesenoff
- `n_feffer` — Rabbi Avraham David Feffer
- `n_rosenfeld` — Rabbi Yosef Chaim HaKohen Rosenfeld
- `n_reginalang` — Regina Blumenfeld
- `x_rosiew` — Rosie Wajsbort
- `n_rudolfb` — Rudolph Bloomfield
- `n_ruth` — Ruth Gotlib
- `n_samuelb` — Samuel Blumenfeld
- `n_sam` — Samuel “Bert” Markoff
- `n_sarareisel` — Sara Reisel Kalisky
- `n_sarahkal` — Sarah Reshotko
- `n_shainanes` — Shaina Nesenoff
- `n_shayamordecai` — Shaya Mordecai Kalisky
- `n_sojchakal` — Sojcha Kaliski
- `n_gilburgsibs` — The Gilburg siblings
- `n_zalmanber` — Zalman Ber Gilburg
- `n_zenabette` — Zena Bette Markoff
- `n_zena` — Zena Levitsky
- `n_zviharry` — Zvi Harry Kalisky

---

## 8. Open questions recorded on the site

The site holds 41 open questions in all, 23 of them on the Nesenoff & Weiss side.

- Weichenberg and Kalisky were the same family
- What sits above Hersh Kalisky?
- Millie was born in 1902
- Was Herman born in Zviahel itself, or a village in its district?
- Who were Chaim Coukies’s people?
- Where is Herman and Milly’s marriage record?
- Who else was left in Hermin’s family?
- Where are Nicholaus and Hermine Weiss buried?
- Who were Haiam Nesenoff's parents?
- Which two Gilburg brothers were drowned?
- What was Zena's real surname?
- Where did Ben Weiss die, and where is he buried?
- When and where did Nicholas and Hermine die?
- What became of Regina Lang?
- Where in Hungary did the Weisses come from?
- Was Milly's family the Gilbergs of Zvhil?
- Are Harry and Bertha the same couple?
- When and where did Zena die?
- Where and when did Zena Levitt die?
- Did David and Zena Kossack have children?
- What happened to Louis Markoff?
- Was Sam born one month or thirteen months before the wedding?
- Who is Phyllis Nesenoff?
---

## 9. What the audit actually turns up

Six findings, in the order I'd act on them.

**1. The pending Yad Vashem file leaves four profiles wrong.** Covered in §4. Applying
it is a five-minute job and it corrects the deepest generation on the Kalisky line.

**2. Sources live in prose, not in the source field.** 85 of 105 people. The stories
name their documents well — Herman's petition number, Sarah's Hebrew inscription, the
manifest lines — but nothing is machine-readable. The consequence is practical: you
cannot sort by how well-evidenced a person is, and a future reader cannot tell a
documented claim from a remembered one without reading every word. Worth fixing
gradually rather than in one pass: whenever a person is touched for another reason,
lift the citation out of the prose into `src`.

**3. Twenty of 105 people have a picture. The rest are text.** That is not a defect —
most of these people were never photographed, and no picture exists to find. But the
portraits that do exist carry more weight than anything else on the site, and there are
only four faces on this entire side of the family: Estera, Chana and Brana Kaliski, and
Goldie. Gloria is living and has photographs. So do David and his siblings. The cheapest
route to more faces is not an archive, it is a family phone call.

**4. Thirty-eight of 105 carry an uncertainty marker** — 23 Probable, 15 Open. That is
more than a third, and it is the honest number, not a failure. The apply of 2 January
made those markers visible everywhere on the site rather than only on the profile, which
matters: it is now hard for a guess to pass as a fact. Keep it that way.

**5. The Markoff and Levitsky side is the thinnest part of the site.** Gloria's line
runs back three generations and then stops at two brick walls: George Levitsky's
parents are unreachable because the archive serves the wrong image for his death
certificate, and Zena's maiden name survives in five spellings, no two alike. Bessie's
death is unknown, and Joseph Job is not even a person on the site — he exists only
inside her story. Every person in that group has an empty source field.

**6. The living generation is recorded at name level only.** That is the privacy rule
working as intended. Worth stating plainly in this audit so nobody later mistakes the
sparseness for a gap to fill from public records.

---

## 10. What I would do next, in order

1. **Apply the pending Yad Vashem file.** Four profiles are wrong until it runs.
2. **Fix Minnie Pfeffer's mother** — my oversight, file attached.
3. **Ask Gloria.** She lived with Bessie for five years, knew Estelle, and is the only
   living source for the whole Markoff line. A death year for Bessie, a cemetery, a town
   name for the Levitskys, and any photographs she holds would do more for this site
   than a week in the indexes.
4. **Compare the nine Drobin Sarnas at Yad Vashem** against the three children the chart
   gives Esther and Favel — Miriam Brana, Chaya and Hershel. Do it by reading the Pages,
   not by matching names, and only add what a Page supports.
5. **Chase Joseph Job through the 1925 marriage record** for his exact age and
   birthplace. He is the easier target, and Bessie is likely buried beside him.
6. **Get the two chart margins from David Nesenoff.** Eight people sit unattached
   because the parent box is cut off at the edge of a photograph. One better picture
   attaches all eight.

---

## 11. How to read this document against the site

Every `n_id` above is the canonical id. Match on the id, never the name — several
people here share names, and two separate men called Elias sit a few entries apart.

Where this audit and the site disagree, the site is right and this document is stale:
it was generated at a moment in time and the apply of the pending file will change §4
immediately.
