# Rosmaryn open data

Open datasets published by [Rosmaryn](https://rosmaryn.app/), a holistic self-knowledge platform that brings together Human Design, astrology and numerology. Licence: [CC BY 4.0](LICENSE). Please credit Rosmaryn with a link to the source page.

## Datasets

### Public domain esoteric books
`data/ouvrages-libres.csv` and `data/ouvrages-libres.json`. Archived on Zenodo: [doi:10.5281/zenodo.24954221](https://doi.org/10.5281/zenodo.24954221) and on Harvard Dataverse: [doi:10.7910/DVN/5OD5DT](https://doi.org/10.7910/DVN/5OD5DT)

7,026 public domain books and open access articles presented by [Rosmaryn Library](https://library.rosmaryn.app/), in 33 languages and 42 subjects, from alchemy and astrology to Kabbalah and the I Ching. 2820 books can be downloaded as PDF on Library.

Columns: `identifiant`, `titre` (title), `auteur` (author), `annee` (year), `langue` (language), `discipline` (subject, in French), `type`, `telechargeable` (PDF available), `page` (book page on Library). The dataset describes the books; it does not contain their text or files.

Live version: https://library.rosmaryn.app/donnees/ · Also on [data.gouv.fr](https://www.data.gouv.fr/datasets/rosmaryn-library-ouvrages-esoteriques-du-domaine-public-et-articles-en-libre-acces) and [Hugging Face](https://huggingface.co/datasets/Rosmaryn/esoteric-public-domain-books). Wikidata: [Q142273352](https://www.wikidata.org/wiki/Q142273352).

### Human Design and astrology frequencies in 100,000 births
`data/statistiques-human-design-astrologie-100000-naissances.csv`

Frequencies computed by Rosmaryn on 100,000 birth moments drawn at random between 1910 and 2025, each one calculated by Rosmaryn's own ephemeris engine (NASA JPL DE430): Human Design type, authority, definition, profile, centers, channels, gates and incarnation crosses; sun and moon signs; numerology life path; and the 72 birth angels. 511 values.

Columns: `famille` (family), `code`, `libelle` (label, in French), `effectif` (count), `part_pourcent` (share in percent), `naissances` (births).

Archived on Zenodo: [doi:10.5281/zenodo.24450935](https://doi.org/10.5281/zenodo.24450935)

Explanations: https://rosmaryn.app/chiffres/ · Also on [Hugging Face](https://huggingface.co/datasets/Rosmaryn/human-design-astrology-frequencies-100k-births). Wikidata: [Q142273414](https://www.wikidata.org/wiki/Q142273414).

### Concordance of angels and demons
`data/concordance-anges-demons.csv` and `data/concordance-anges-demons.json`

182 angels, Watchers and spirits named in three public domain texts: the Book of Enoch (R. H. Charles, 1912, with spellings from François Martin's French translation, 1906), the Key of Solomon (S. L. MacGregor Mathers, 1889) and the Goetia (L. W. de Laurence edition, 1916), with chapter, verse and page for each mention. Every reference was found in the text.

Archived on Zenodo: [doi:10.5281/zenodo.24500575](https://doi.org/10.5281/zenodo.24500575)

Page: https://library.rosmaryn.app/concordance/anges-et-demons/ · Also on [Hugging Face](https://huggingface.co/datasets/Rosmaryn/angels-and-demons-enoch-solomon-goetia). Wikidata: [Q142273461](https://www.wikidata.org/wiki/Q142273461)

### Wikipedia pageviews of esoteric topics, 2016-2026
`data/wikipedia-consultations-sujets-esoteriques-2016-2026.csv`

Monthly pageviews (human readers, automated traffic excluded) of the Wikipedia articles on 33 esoteric and divinatory topics, in French, German, English, Spanish, Italian and Portuguese, from January 2016 to October 2026: 23,339 rows, 185 topic-language pairs. Source: Wikimedia Pageviews API and Wikidata (CC0).

Columns: `wikidata`, `sujet` (English topic title), `langue` (language edition), `article`, `mois` (year-month), `vues` (views).

Archived on Figshare: [doi:10.6084/m9.figshare.35106571](https://doi.org/10.6084/m9.figshare.35106571) · Also on [Hugging Face](https://huggingface.co/datasets/Rosmaryn/wikipedia-pageviews-esoteric-topics-2016-2026). Wikidata: [Q142322602](https://www.wikidata.org/wiki/Q142322602).

### I Ching bibliography
`data/yi-king-bibliographie.csv`

800 translations, commentaries, studies and divination guides of the I Ching, in nine languages, from the classical Chinese text to 2026 editions: 729 books, 58 public domain works and 13 articles or reference pages; 647 carry an ISBN. Gathered from Open Library, national library catalogues and booksellers' records.

Columns: `identifiant`, `titre` (title), `auteur` (author or translator), `annee` (year, empty when unknown), `langue` (language), `type`, `isbn`, `page` (book page on Rosmaryn Library).

Archived on Mendeley Data: [doi:10.17632/49n73rk8wx.1](https://doi.org/10.17632/49n73rk8wx.1) · Wikidata: [Q142322606](https://www.wikidata.org/wiki/Q142322606).

### Planetary correspondences in Agrippa (1651)
`data/agrippa-correspondances-planetaires.csv`

347 correspondences between the seven classical planets and things of nature (elements, humours, metals, stones, plants, animals, birds), as listed by Heinrich Cornelius Agrippa in Book I, chapters XXIII to XXIX, of the 1651 English translation of the Three Books of Occult Philosophy ([scan](https://archive.org/details/b30335231)). Every entry was checked against the text; 62 doubtful readings were left out.

Columns: `planete_en`, `planete_fr`, `chapitre` (chapter of Book I), `categorie_en`, `categorie_fr`, `graphie_transcription` (word as printed in 1651), `nom_anglais_moderne` (modern English name), `extrait` (exact passage).

Archived on Zenodo: [doi:10.5281/zenodo.24517534](https://doi.org/10.5281/zenodo.24517534) · Wikidata: [Q142322610](https://www.wikidata.org/wiki/Q142322610).

## Use from JavaScript

```bash
npm install rosmaryn-open-data
```

```js
const rod = require('rosmaryn-open-data');
rod.statistics;       // Human Design and astrology frequencies in 100,000 births
rod.books;            // 7,026 public domain esoteric books
rod.angelsAndDemons;  // concordance of angels and demons
rod.wikipediaPageviews;     // monthly Wikipedia pageviews of 33 esoteric topics, 2016-2026
rod.iChingBibliography;     // 800 I Ching translations, commentaries and studies
rod.agrippaCorrespondences; // 347 planetary correspondences from Agrippa (1651)
```

Package page: [npmjs.com/package/rosmaryn-open-data](https://www.npmjs.com/package/rosmaryn-open-data). Explore the data online: [rosmaryn-dev.github.io/rosmaryn-open-data](https://rosmaryn-dev.github.io/rosmaryn-open-data/).

## About Rosmaryn

- [rosmaryn.app](https://rosmaryn.app/): free calculators and encyclopedia
- [Rosmaryn Pro](https://rosmaryn.pro/): software for practitioners
- [Rosmaryn Academy](https://academy.rosmaryn.app/): online courses
- [Rosmaryn Library](https://library.rosmaryn.app/): esoteric bookshop and public domain library
- [Rosmaryn on Wikidata](https://www.wikidata.org/wiki/Q142272681)
