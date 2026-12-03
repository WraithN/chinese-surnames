# Chinese surnames — 109 surnames with pinyin, meaning and frequency rank

**[Searchable version, with the same table plus a name generator →](https://namefolk.app/chinese-last-names/)**

![The surname table on Namefolk, showing rank, characters, pinyin and meaning](screenshot.jpg)

Open data for the Chinese surname list published at
[Namefolk](https://namefolk.app/chinese-last-names/). One row per surname: the characters, the reading in
Hanyu Pinyin (tone marks included, plus a plain-ASCII column for search and
matching), a gloss of the characters as they are used today, and a frequency
rank for the surnames whose position is well established.

The site is the readable half — search by meaning or first letter, filter by
initial, and pair a surname with a given name — and this repository is the
machine-readable half. Both are generated from the same library, so a
correction made in one place lands in the other.

## Files

| File | What it is |
| --- | --- |
| `surnames.csv` | 109 rows, UTF-8, one surname per row |
| `surnames.json` | the same data as a JSON array, keys identical to the CSV headers |

## Columns

| Column | Example | Notes |
| --- | --- | --- |
| `rank` | `1` | Position in the frequency table. Empty for surnames whose rank is not well established — an empty cell means unknown, not zero. |
| `hanzi` | `王` | The surname as it is written. |
| `pinyin` | `Wáng` | Hanyu Pinyin with tone marks. |
| `pinyin_plain` | `Wang` | The same reading without diacritics, for search and for systems that cannot store them. |
| `meaning` | `king, royal` | A gloss of the characters **as used today**, not an etymology of the family. |
| `rarity` | `common` | `common`, `mid` or `rare`, by how often the surname is carried. |
| `tags` | `classic` | Space-separated style tags. |

## What this data is not

- **Not an etymology.** 王 is glossed "king" because that is what the character
  means; it does not mean every Wang descends from royalty. Most Chinese
  surnames are place names, titles, or a character borrowed from an ancestor,
  and the claimed origins are clan legend more often than record.
- **Not a complete registry.** Several thousand surnames are recorded
  historically; a hundred cover the great majority of people. These 109 are the
  ones a reader will actually meet.
- **Not the whole name.** A Chinese name is a surname plus a given name. This
  dataset contains only the surname half.

## Reading notes

The same sound maps to several characters — 张 and 章 are both Zhāng; 肖 and 萧
are both Xiāo. Pinyin alone cannot tell you which surname you have met; only the
characters can. Compound surnames (欧阳, 司马, 上官, 诸葛) take two characters
and are marked by their length.

The surname is written **first** in Chinese and **last** when romanised for
English readers, which is why 王小明 becomes Xiaoming Wang. Both orders describe
the same person.

## Using it

The data is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
Use it commercially or not, as long as you credit it:

> Surname data from Namefolk — https://namefolk.app/chinese-last-names/

If you spot a wrong reading or a misleading gloss, open an issue or email
support@namefolk.app. Corrections go into the library that generates this file,
so they appear here and on the site at the same time.

## Elsewhere on Namefolk

- [Chinese last names — searchable, with the full table](https://namefolk.app/chinese-last-names/)
- [Chinese names — how a surname and given name fit together](https://namefolk.app/chinese-names/)
- [Chinese name generator](https://namefolk.app/)
