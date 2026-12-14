# The Hebrew Bible in English

This is the Hebrew Bible (the Tanakh) in English, word by word and verse by verse. The Selah project made it.

## What is in this repository

Every verse has its own file, `<book>/<chapter>/<verse>.json`. Each book has its own folder.

`manifest.edn` describes the rendering. `PROVENANCE.md` says how it was made. `NOTES.md` lists the verses corrected by hand.

Each verse file has the reference (`book`, `chapter`, `verse`, `ref`), the whole verse in English (`translation`), and a row for each Hebrew word (`tokens`): the Hebrew word (`surface`) and its English gloss (`gloss`). `model` and `timestamp` record which model wrote the verse and when.

Some rows also have `lemma`, the OSHB lemma of the word.

An ⟨את⟩ row may have `marks`: the words the את points to.

Psalm 23:1, with the record fields left out:

```json
{"translation":"A psalm of David: Yehwah ⟨is⟩ my shepherd, I shall not lack.","tokens":[{"surface":"מזמור","gloss":"A psalm"},{"surface":"לדוד","gloss":"of David"},{"surface":"יהוה","gloss":"Yehwah"},{"surface":"רעי","gloss":"my shepherd"},{"surface":"לא","gloss":"not"},{"surface":"אחסר","gloss":"I shall lack"}]}
```

יהוה is the four-letter Name. ⟨is⟩ is a word English needs that the Hebrew does not write.

## How to read it

We transliterate the four-letter Name of God the way the Hebrew text points it: Yehwah, Yehowah, Yehwih or Yehowih, and once Yahwah (Psalm 144:15). We do not put a title like "the LORD" in its place.

Elohim, El, Eloah, Shaddai and Adonai are written as they are in the Hebrew.

We keep some Hebrew words in transliteration, such as chesed, nefesh, torah, Sheol and mashiach.

Words in angle brackets ⟨like this⟩ are not in the Hebrew. We added them so the English reads properly: is, are, articles and connecting words.

⟨את⟩ marks each place the Hebrew writes את as the sign of the direct object or as the word for "with".

## The Hebrew text

The Hebrew text, lemmas and morphology: Original work of the Open Scriptures Hebrew Bible available at https://github.com/openscriptures/morphhb (editors Daniel Owens and David Troidl).

The text of the WLC is in the [Public Domain](https://creativecommons.org/publicdomain/mark/1.0/). Lemma and morphology data are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Changes: the Hebrew word in each token row is written without its points and accents; the glosses and the verse renderings are new work of the Selah project, made with the OSHB lemma and morphology as input; some token rows carry the OSHB lemma in a `lemma` field.

## License

You can use this under CC BY-SA 4.0. The terms are in [LICENSE.md](LICENSE.md).

## Corrections

If you find a mistake, open an issue or a pull request here: https://github.com/selah-project/selah-en. [CONTRIBUTING.md](CONTRIBUTING.md) says what to include.

## On s33k3r.com

You can read this rendering with the Hebrew at https://s33k3r.com, token by token, interlinear or in parallel. The other languages are listed at https://s33k3r.com/learn/languages/index
