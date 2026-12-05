# Panko decks

Ready-made Anki decks built and checked with [Panko](https://github.com/NotAHill/panko), for any language Panko
teaches. Every card has an example sentence, most have a picture, and the words and sentences are read aloud.

## The decks

| Language | Deck | What's in it |
|---|---|---|
| Moroccan Darija | Moroccan Arabic (Peace Corps), `darija-peace-corps` | 424 words and 304 phrases from the Peace Corps Morocco textbook |

Only Darija so far: the library is new, and decks come from learners who build one with Panko. A deck for your
language could be the first (see [Add a deck](#add-a-deck)). `index.json` is the full, current list.

## With Anki only

Open [Releases](https://github.com/NotAHill/panko-decks/releases), download a deck's `.apkg` and open it with
Anki. The deck appears under `Panko::`. There is no review history in it, so you start from new cards. Importing a
newer version later updates the cards you already have instead of adding copies.

## With Panko

Panko runs on your own computer (free, no account) or on a hosted Panko you've been invited to. To install it:

```bash
uv tool install pankohub     # the command is `panko`; then `panko hub` opens it in your browser
```

Then, in the terminal:

```bash
panko library list                       # the decks here; the ones for your languages are marked
panko library get darija-peace-corps     # download one (checked against index.json) and add it
```

Or open **Library** in `panko hub`: decks for the languages you learn come first, the rest are folded away. Adding a
deck works like adding any source: a word you already have keeps your card (and gains the deck's sentences), a near
one waits for you to decide, a word you rejected stays rejected, and the rest land in your inbox. From there you
keep building your own deck: add your own lessons, a teacher's sheets or a textbook, and Panko adds only the words
you don't have yet. The hub's **help** page explains each step.

## What's here

- `index.json`: the list of decks (counts, licences, sizes, sha256 of each file, a few sample cards). Panko reads it.
- The files themselves are attached to [Releases](https://github.com/NotAHill/panko-decks/releases), one release per
  deck version: a `.panko.zip` (for Panko) and an `.apkg` (for Anki).

## Add a deck

Built a deck with Panko that others could use? `panko publish` makes everything a release here needs (the
`.panko.zip`, the `.apkg`, the `index.json` entry and a report) and checks it first: every photo's licence, no private
sentences, no names.

```bash
panko publish my-deck --title "Spanish: food" --tag topic::food --dry-run   # what goes in, what's left out
```

Drop `--dry-run` to build it, then open an issue or a pull request here with the files. Nothing is uploaded for you.

## Licences

- **Card text** (words, glosses, notes, example sentences written for Panko): [CC BY-SA 4.0](LICENSE.md).
- **Example sentences from a source** keep that source's terms and name it on the card. The Peace Corps
  *Moroccan Arabic* textbook is a work of the US government (public domain).
- **Photos** keep their own licences (CC, public domain, Pexels, Pixabay). Each deck's `credits.json` lists the
  author, licence and page of every photo, and the index counts them per licence. Some are non-commercial (NC) or
  no-derivatives (ND): the decks are free, and they stay free.
- **Drawings** were made for Panko with an image model. **Audio** is speech synthesis.

Found a wrong card? [Open an issue](https://github.com/NotAHill/panko-decks/issues) with the deck, the card's word
and what's wrong. A problem with Panko itself goes to [Panko's issues](https://github.com/NotAHill/panko/issues).
