# Panko decks

Ready-made Anki decks for **Moroccan Darija**, built and checked with
[Panko](https://github.com/NotAHill/panko). Every card has an example sentence, most have a picture, and the
words and sentences are read aloud.

## With Anki only

Open [Releases](https://github.com/NotAHill/panko-decks/releases), download a deck's `.apkg` and open it with
Anki. The deck appears under `Panko::`. There is no review history in it, so you start from new cards. Importing a
newer version later updates the cards you already have instead of adding copies.

## With Panko

```bash
panko library list                       # the decks here, and which fit your Panko
panko library get darija-peace-corps     # download one (checked against index.json) and add it
```

Or open **Library** in `panko hub`. Adding a deck works like adding any source: a word you already have keeps your
card (and gains the deck's sentences), a near one waits for you to decide, a word you rejected stays rejected, and
the rest land in your inbox. From there you keep building your own deck.

## What's here

- `index.json`: the list of decks (counts, licences, sizes, sha256 of each file, a few sample cards). Panko reads it.
- The files themselves are attached to [Releases](https://github.com/NotAHill/panko-decks/releases), one release per
  deck version: a `.panko.zip` (for Panko) and an `.apkg` (for Anki).

## Licences

- **Card text** (words, glosses, notes, example sentences written for Panko): [CC BY-SA 4.0](LICENSE.md).
- **Example sentences from a source** keep that source's terms and name it on the card. The Peace Corps
  *Moroccan Arabic* textbook is a work of the US government (public domain).
- **Photos** keep their own licences (CC, public domain, Pexels, Pixabay). Each deck's `credits.json` lists the
  author, licence and page of every photo, and the index counts them per licence. Some are non-commercial (NC) or
  no-derivatives (ND): the decks are free, and they stay free.
- **Drawings** were made for Panko with an image model. **Audio** is speech synthesis.

Found a wrong card? Open an issue with the card's word and what's wrong.
