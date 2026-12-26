# First words by age (American English, 98 words)

For 98 common first words in American English: the percent of children aged 17 to 19, 23 to 25 and 28 to 30 months who say each word, as reported by a parent, and the month by which half of children say it. Two studies side by side, so changes between them can be seen.

Web page with the same numbers: https://wibbo.app/first-words-by-age/

To cite it: https://doi.org/10.5281/zenodo.25372945 (always the newest version, on Zenodo)

## File

`first-words-by-age.csv`, one row per word, 13 columns:

| Column | Meaning |
|---|---|
| word | The word as a parent would say it (Mama, not mommy) |
| group | One of 10 groups: People and me, Food and drink, Animals, and so on |
| pct_17_19_months, pct_23_25_months, pct_28_30_months | Newer study: percent of children at that age who say the word |
| half_say_it_by_month | First month where at least half of children of that age, give or take a month, say it, and it stays at half or more. 17 means 17 months or younger |
| earlier_pct_17_19_months, earlier_pct_23_25_months, earlier_pct_28_30_months | Earlier study, same question, a different group of children |
| source_name, source_url | Where the numbers come from |
| last_checked | Date the numbers were worked out (YYYY-MM-DD) |
| notes | Name used on the checklist when it differs, and other notes |

## Method

- Source: Wordbank, an open database of children's vocabulary, files `EnglishWS_Marchman_Norming2` (newer) and `EnglishWS_Marchman_Norming` (earlier) in https://github.com/langcog/wordbank (raw_data/English_American_WS).
- Both studies used the MacArthur-Bates CDI: Words and Sentences, a word checklist filled in by parents.
- Newer study: 2,169 checklists, ages 16 to 30 months; 384 at 17 to 19 months, 602 at 23 to 25, 544 at 28 to 30. About 100 children appear more than once, at different ages (our estimate).
- Earlier study: 1,408 checklists; 262, 313 and 256 at the same ages. 5 checklists Wordbank marks as outside the study's sample are left out.
- The words come from Wibbo's own list of 100 first words. "All done" and "in" are left out: no single clear match on the checklist. Where the checklist uses another name (mommy, telephone, teddybear), the notes column says so.
- Built with `scripts/first-words-by-age.py` in the wibbo.app site repository.

## Limits

- Parents ticked the words. Nobody tested the children.
- American English. Some of the newer group appears to come from Canada, and about one family in six in that group also reported another language.
- Nothing before 16 months: many early words began sooner than this data can show.
- It describes a group. It cannot say whether one child is on track.
- The two studies recruited differently (part of the newer group came through Facebook and Amazon MTurk) and their families differ in schooling. A gap between them may come from who took part, not from children changing.

## License and credit

CC BY 4.0. Free to use, also in paid work. Please keep this credit:

Wibbo, First words by age (wibbo.app/first-words-by-age), from Wordbank data (Frank et al., 2017; Marchman, Dale & Fenson, 2023; Fenson et al., 2007). CC BY 4.0.

Sources:

- Frank, Braginsky, Yurovsky and Marchman (2017), Wordbank: An open repository for developmental vocabulary data. Journal of Child Language. https://doi.org/10.1017/S0305000916000209
- Marchman, Dale and Fenson (2023), The MacArthur-Bates Communicative Development Inventories: User's Guide and Technical Manual, 3rd edition.
- Fenson, Marchman, Thal, Dale, Reznick and Bates (2007), 2nd edition.

None of them made, checked or endorsed this dataset. The CDI checklist itself is copyrighted by the CDI Advisory Board; this dataset holds results for 98 words, not the checklist.

Made by Wibbo (https://wibbo.app), a first-words app for children aged 2 to 5, from Pulipe Tech. Questions: hello@wibbo.app
