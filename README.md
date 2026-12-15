# Pshat (פשט): open content

The Hebrew Bible in two layers, verse by verse: the traditional text and contemporary Hebrew, with a short story behind every chapter.

Everything here is released under the [Creative Commons Attribution-ShareAlike 4.0 International licence (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/), except the fonts embedded in the EPUB (see below). The full licence text is in [LICENSE](LICENSE).

## What is in this folder

| Path | Contents |
|---|---|
| `content/` | 929 JSON files, one per chapter: contemporary Hebrew by verse number (`modern`), a chapter title, and "the story behind the chapter" (`story`). The traditional text is in `orig/`. |
| `orig/<BOOK>/<NNN>.json` | 929 JSON files, one per chapter: the traditional text (MAM) with vowels and cantillation marks. See "The `orig/` files" below. |
| `tanakh-modern-he.epub` | The complete e-book: the traditional text, the contemporary layer and the stories. |
| `LICENSE` | CC BY-SA 4.0 legal code. |

## The traditional Hebrew text

**Miqra according to the Masorah (MAM)**, from [Hebrew Wikisource](https://en.wikisource.org/wiki/User:Dovi/Miqra_according_to_the_Masorah#beginning) contributors, under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

בעברית: [מקרא על פי המסורה](https://he.wikisource.org/wiki/%D7%9E%D7%A7%D7%A8%D7%90_%D7%A2%D7%9C_%D7%A4%D7%99_%D7%94%D7%9E%D7%A1%D7%95%D7%A8%D7%94), ויקיטקסט.

MAM was prepared by Seth (Avi) Kadish from materials he developed at Hebrew Wikisource, with major technical assistance from Erel Segal-Halevi and Benjamin Denckla. The copy used here is the MAM-simple JSON edition (MAM versification) from [bdenckla/MAM-basics](https://github.com/bdenckla/MAM-basics/tree/538650f7a9a50d6eb30c403d426de04458c781e2/MAM-simple/json-vtrad-mam), commit `538650f7a9a50d6eb30c403d426de04458c781e2`.

### What was changed from MAM

The wording, spelling, vowels and cantillation marks were not edited. The changes are in markup and presentation:

- Converted from JSON to e-book pages, with verse numbers and styling, and to the simpler JSON files in `orig/`.
- Where the written and read forms differ (ketiv and qere), both are shown: the ketiv in round brackets, then the qere. Words read but not written are in square brackets, and words written but not read are in round brackets.
- Section breaks are shown as the letters פ and ס.
- In the passages with two cantillation systems (such as Genesis 35:22), only the combined form is shown.
- The editors' notes in the MAM-simple files are not shown.

### The `orig/` files

Book codes, chapter numbers and verse numbers match `content/` (MAM versification, 23,202 verses). Each file has `book`, `chapter` and `verses`. Positions (`at`, `len`) count characters in `text`. Each verse has:

| Field | Meaning |
|---|---|
| `verse` | Verse number |
| `text` | The verse as shown in the e-book: ketiv in round brackets followed by the qere, and the other display rules listed above |
| `kq` | Ketiv and qere places: `at`, `len`, `ketiv`, `qere`. `ketiv` is null for a word read but not written; `qere` is null for a word written but not read. Places where MAM marks the difference as trivial are not listed. |
| `break_after` | Section break after the verse: `petucha`, `setuma` or `inverted_nun` |
| `breaks_inside` | The same marks inside a verse: `at`, `len`, `type` |
| `letters` | Letters written `large`, `small` or `hung`: `at`, `len`, `style` |
| `repeated_ending` | The verse repeated at the end of a book, in round brackets in `text`: `at`, `len` |

Fields other than `verse` and `text` appear only where they apply. These files are adapted from MAM and released under CC BY-SA 4.0.

## The contemporary Hebrew layer and the chapter stories

Adaptations based on MAM: written with AI (Claude) under the direction of Yuval Pecht. © 2026 Yuval Pecht, [yuval.haphazard.one](https://yuval.haphazard.one/). Released under CC BY-SA 4.0.

They are a reading aid, not an authorised translation or a binding commentary.

## How to credit this work

> Pshat (פשט), © 2026 Yuval Pecht, CC BY-SA 4.0. Based on Miqra according to the Masorah, Hebrew Wikisource, CC BY-SA 4.0.

If you change the material, say so, and share your version under the same licence.

## Corrections

Corrections are welcome. By submitting one, you agree to release it under CC BY-SA 4.0.

## Fonts

The EPUB embeds Tanakh Serif and Tanakh Sans, modified versions of the Noto fonts by The Noto Project Authors, under the SIL Open Font License 1.1. The licence text is inside the EPUB.
