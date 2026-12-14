# The Hebrew Bible in English

A word-by-word and verse-by-verse rendering of the Hebrew Bible (the Tanakh) into English, made by the Selah project.

## What is in this repository

One file for each verse, `<book>/<chapter>/<verse>.json`, in one folder for each book.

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

The four-letter Name of God is written as the Hebrew text points it: Yehwah, Yehowah, Yehwih or Yehowih. No title is put in its place.

Elohim, El, Eloah, Shaddai and Adonai are written as they are in the Hebrew.

Angle brackets ⟨like this⟩ mark words that are not in the Hebrew. They were added so the English reads: is, are, articles and connecting words.

⟨את⟩ marks each place the Hebrew writes את as the sign of the direct object or as the word for "with".

## The Hebrew text

The Hebrew text, lemmas and morphology: Original work of the Open Scriptures Hebrew Bible available at https://github.com/openscriptures/morphhb (editors Daniel Owens and David Troidl).

The text of the WLC is in the [Public Domain](https://creativecommons.org/publicdomain/mark/1.0/). Lemma and morphology data are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Changes: the Hebrew word in each token row is written without its points and accents; the glosses and the verse renderings are new work of the Selah project, made with the OSHB lemma and morphology as input; some token rows carry the OSHB lemma in a `lemma` field.

Open Scriptures does not endorse this work.

## License

This rendering is licensed under CC BY-SA 4.0: see [LICENSE.md](LICENSE.md).

## Corrections

To report an error, open an issue or a pull request in this repository: https://github.com/selah-project/selah-en. [CONTRIBUTING.md](CONTRIBUTING.md) says what to include.

## On s33k3r.com

Read this rendering beside the Hebrew at https://s33k3r.com. All the languages: https://s33k3r.com/learn/languages/index
