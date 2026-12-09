# J. Waterworth, The History of the Council of Trent (1848): a corrected text from four scans

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24762103.svg)](https://doi.org/10.5281/zenodo.24762103)

The historical essays that J. Waterworth printed before his translation of the Canons and Decrees of the Council of Trent (London, 1848). Part First, in twelve chapters, tells how the Council came to be called, from Leo X and Luther to Paul III. Part Second gives the history of each of the twenty-five sessions: who was present, what was debated, and what was decided. It is a nineteenth-century Catholic history; its first chapter discusses the earlier histories of the Council by Fra Paolo Sarpi and Pallavicino.

Prepared by Andrew McAlorum ([ORCID 0009-0001-0877-2043](https://orcid.org/0009-0001-0877-2043)) for [Way of Saints](https://wayofsaints.com).
About 84,000 words, in 37 parts. The translation of the Canons and Decrees that follows it in the book is in the companion repository `council-of-trent-waterworth`.

## Why this exists: what it adds to the scans

The scans on the Internet Archive are pictures of pages. The Archive also makes an automatic text of each
scan (OCR), but that text has not been corrected. It is full of misread words, mixes in running heads, page
numbers and footnotes, breaks words across lines, and is not divided into the book's own chapters. You can read the scans, but
you cannot easily search, quote, reuse or study their text.

This repository gives the text itself, corrected and divided the way the book divides it, in two forms: a JSON
file for software and a plain text file for reading. The edition, the scans and every step of the method are
recorded below, so the text can be checked against the page and its limits are known. It is released under CC BY 4.0, so anyone may use it
for any purpose, with credit.

**Other copies online.** In December 2026 no corrected text of Waterworth's history was found: not on Project Gutenberg or Wikisource. The transcriptions of Waterworth online give only his translation of the decrees.

## Source

- **Edition:** *The Canons and Decrees of the Sacred and Oecumenical Council of Trent*, translated by the Rev. J. Waterworth, to which are prefixed essays on the external and internal history of the Council (London: C. Dolman, 1848; reprinted by Burns and Oates). In the public domain.
- **Scans** on the Internet Archive:
  - https://archive.org/details/cu31924029369760
  - https://archive.org/details/TheCanonsAndDecrees
  - https://archive.org/details/canonsdecreesofc0000revj
  - https://archive.org/details/thecanonsanddecr00unknuoft

A fifth scan, of the 1896 reprint (`canonsdecreesofs0000coun`), lays the book out differently and was not used for the history.

## Files

| File | What |
|---|---|
| `book.json` | `title`, `author`, `written`, `edition` and `chapters`, each with `part` (Part First or Part Second), `title`, `subtitle` and `paragraphs`. The first paragraph of each is Waterworth's own summary of it. |
| `book.txt` | The same, as plain text |

## Method

1. **Chapters.** In each scan, the headings "CHAPTER I." to "CHAPTER XII." and "SESSION I." to "SESSION XXV." were found in order, each standing alone on its line. The table of contents prints each title on its heading's line, so it is not mistaken for the text. The search for each heading stops at the book's next part, so a missed heading does not run on into the decrees.
2. **Cleaning.** Running heads ("HISTORY OF THE COUNCIL OF TRENT", the years in the margins), page numbers and footnotes were removed, and words broken across lines rejoined.
3. **Comparing scans.** The OCR of the four scans was compared word by word, a chapter at a time. Where the scans disagree, the reading that is more often a real word is kept. A chapter whose heading a scan missed was left out of that scan's comparison.
4. **Titles.** Part First's chapters take their titles from Waterworth's table of contents. Part Second's sessions are titled with the session's subject and dated, as in the companion repository.

### How much the text improves on the scans' OCR

The share of lower-case words that are not in a spelling dictionary:

| Text | Not in the dictionary |
|---|---|
| The Internet Archive's OCR of scan `cu31924029369760` | 2.99% |
| The Internet Archive's OCR of scan `TheCanonsAndDecrees` | 2.99% |
| The Internet Archive's OCR of scan `canonsdecreesofc0000revj` | 5.08% |
| The Internet Archive's OCR of scan `thecanonsanddecr00unknuoft` | 3.06% |
| **This text** | **0.55%** |

This is a rough upper bound on the errors: it also counts Latin, Italian and German words, old spellings and names, of which this history has many. The scans' OCR covers the whole book, the decrees included.

## Conventions

Spelling, capitals and punctuation are the book's.

## Known limits

- **Some OCR errors remain**, most often in names and in the summaries at the head of each chapter. The text was corrected by machine and has not yet been proofread in full by a person. Corrections are welcome.
- **Waterworth's footnotes are left out.** They are mostly his references to his sources, among them Pallavicino and Luther's letters. A few fragments may remain where a note ran into the text.
- Waterworth's preface is not included. Page numbers are not recorded.

## How to cite

Use "Cite this repository" on GitHub, or the DOI [10.5281/zenodo.24762103](https://doi.org/10.5281/zenodo.24762103), which always leads to the latest version (this first release, v0.1, is [10.5281/zenodo.24762104](https://doi.org/10.5281/zenodo.24762104)). Please cite the original book as
well, as given under Source.

## Corrections

Corrections are welcome as an issue or a pull request. Please give the chapter or session and, if you can, the page of the scan.

## Licence

The book is in the public domain.
This text is released under CC BY 4.0 (see `LICENSE`): you may use it for any purpose, commercial use
included, provided you credit Andrew McAlorum (citing the DOI) and say if you changed it. Versions released before
December 2026 were CC0 1.0 and stay so.
