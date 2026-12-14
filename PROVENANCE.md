# How this rendering was made

English. 23,213 verses, 305,508 tokens.

The Hebrew is the Westminster Leningrad Codex as the Open Scriptures Hebrew Bible (OSHB) publishes it. The
models were given each word's consonants, points and accents, and its OSHB lemma and morphology.

This file says how the text was made and what went wrong along the way. The verses corrected by hand are
listed in [NOTES.md](NOTES.md).

## The rules

Every verse was rendered from its own Hebrew, first word by word and then as a sentence. These rules apply
to every verse:

1. **The Hebrew comes first.** Where the English and the Hebrew differ, the Hebrew is right.
2. **The Name is transliterated as the Hebrew points it.** יהוה is written Yehwah, Yehowah, Yehwih or
   Yehowih, and once Yahwah (Psalm 144:15), by the vowels of the UXLC 2.5 text at that place. We do not put
   a title in its place. Until 2026-12-14 this rendering wrote YHWH. Elohim, El, Eloah, Shaddai and Adonai
   are written as they are in the Hebrew. In the Aramaic of Daniel and Ezra, so are Elah and Mare.
3. **Every את is shown.** את is the marker of the definite object (Strong's H853) and also the preposition
   "with" (H854, and "from" in the compound מֵאֵת). It is written ⟨את⟩ once for each time it is in the
   Hebrew, in the word row and in the sentence.
4. **Added words are bracketed.** A word English needs that the Hebrew does not write goes in
   ⟨angle brackets⟩.
5. **Each verse is rendered alone.** The model did not see later verses, and no later teaching was read
   back into an earlier verse.

Each verse file names the model that wrote it (`"model"`) and when (`"timestamp"`).

## Which model wrote the verses

| model | verses | when |
|---|---|---|
| GLM-5.3 (z.ai) | 16,241 | August 2026, the second pass |
| GLM-4.5 (z.ai) | 3,470 | May to July 2026, the first rendering |
| GLM-5.2 (z.ai) | 3,057 | July 2026, verses flagged and rendered again |
| GLM-5.1 (z.ai) | 283 | May 2026 |
| Claude (opus-4.8), one verse at a time | 162 | July 2026, the hard verses |

## The passes

The rendering was made in passes. Each is kept as a tag in this repository, so you can compare any two.

- **v1** (`v1-final`, 2026-08-27). The first full rendering, May to August 2026, with its corrections:
  - 92 verses had "Lord GOD" where the Hebrew has the Name. The Name was put back.
  - The divine titles (Adonai, Elohim, El, Eloah, Shaddai) and the Aramaic ones (Elah, Mare) were made
    consistent.
  - 185 hard verses were rendered one at a time.
  - Every את was checked for its mark, the "from" compound included (2026-07-24).
  - Four places had the mark on אוֹת "sign" (H226), which is a different word. The mark was removed there.
- **v2** (`v2-final`, 2026-08-30). The whole text rendered again under the written rules.
- **v3** (`v3-final`, 2026-09-11). v1 and v2 were compared verse by verse and one was chosen or the two were
  combined, under six rules set on 2026-09-02. **v3 is the English on `main`.**
- **v4 to v6**. Later passes, kept as tags. They do not replace v3.

## Corrections to v3 (main)

- **2026-09-05 to 09-11.** Hebrew words that had drifted from OSHB were restored. Instruction text that had
  leaked into two glosses was removed (Dan 3:12, 3:29). 932 glosses held a correction note in place of the
  corrected word, and 86 held the model's comment on its choice. Both were replaced with the gloss.
- **2026-09-06.** In 1,163 verses the word row had ⟨את⟩ marks that the sentence lacked, and they were
  inserted into the sentence. In many verses this was done badly: a mark was put inside a word
  ("Elo⟨את⟩ him"), before a verb, or with no object after it. The damage was found on 2026-10-06 and
  repaired, as described below.
- **2026-10-04.** 1 Sam 17:4 and 17:23: הַבֵּנַיִם is rendered "the-man-of-the-between-two", so the dual
  can be seen.
- **2026-10-06 to 10-07, the repair of the marks.** It began with one word, ראשיהם ("their heads").
  - 790 rows in 704 verses: where the object marker carries a pronoun (אֹתוֹ, אֹתָם and the like), the row
    now says the pronoun: "⟨את⟩ him", "⟨את⟩ them" (Ezek 7:18).
  - 28 rows in 26 verses: a bracket had been joined into a word ("⟨the⟩ir"). These were separated
    ("their", Exod 38:17).
  - 124 verses damaged on 2026-09-06 were fixed where the fix was certain. Another 843 were fixed by a
    model (GLM) in three runs. The model was allowed to move ⟨את⟩ and nothing else. Each answer was checked
    before it was kept: the words are the same once marks and prepositions are set aside, the sentence has
    as many marks as the row, no mark is joined to a letter, and none comes before punctuation. The prompts
    and raw answers of the third run are kept in the Selah repository. The records of the first two runs
    were overwritten by a later run, so their results are only in these commits.
  - 36 verses were read against their Hebrew one at a time (Num 20:28 "and Aaron died"; Gen 35:3 "the El
    who answered ⟨את⟩ me"; Jer 41:9 "the pit").
- **2026-10-07, a mistake and its correction.** During that repair, the preposition את "with" (H854) was
  wrongly treated as if the mark belonged only to the object marker. ⟨את⟩ was removed from "with" and
  "from" rows in 420 verses (`e6d1f5c03`), and the model, given the same instruction, removed more. That
  broke rule 3. It was caught the same night and put back (`1cc3f8ab1`): 685 rows in 610 verses have ⟨את⟩
  again, after the preposition and before its object: "with ⟨את⟩ him", "from ⟨את⟩ my lord the king",
  "away from ⟨את⟩ me". Each verse was checked: with the restored marks taken out, the verse is as it was
  before; the sentence has as many marks as the row; no mark is joined to a letter, left alone, or inside
  a bracket.

122 verses could not be placed with certainty by that step. They were finished the same morning: 94 by
putting the mark at the place nearest the Hebrew word, each one read afterward, and 28 one at a time. In
six rows the mark had been written for a "with" that the English did not have, and the word was written
in. See [NOTES.md](NOTES.md).

After this, in all 23,213 verses, the sentence has as many ⟨את⟩ as the word row, no mark is joined to a
letter, and none comes before punctuation. All 888 H854 words carry the mark.

## Where two taggings disagree

In 45 verses the OSHB lemma and the TAHOT tagging disagree on whether an את is the object marker or the
preposition "with". The mark is shown either way.

## License

CC BY-SA 4.0. The terms and the credit to the Open Scriptures Hebrew Bible are in [LICENSE.md](LICENSE.md).
