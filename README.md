# Language decks: Chinese, Japanese, Vietnamese

Three large Anki vocabulary decks (CC-CEDICT, JMdict, Kaikki/Wiktionary) with better meanings, many more example sentences
and new words. Updates are installed inside Anki and never touch your own notes or your learning progress.

## What do I need?

| You are… | Do this |
|---|---|
| **New: you don't have the decks yet** | 1. Download the deck for your language from [Complete decks](https://github.com/0Duc0/anki-language-decks/releases/tag/decks-2026-11-19) and import it (double-click the `.apkg`).<br>2. Install the add-on [Tsun Language Decks Manager](https://github.com/0Duc0/anki-tools/releases?q=language-decks-manager).<br>3. Download the newest [deck update](https://github.com/0Duc0/anki-language-decks/releases/latest) and apply it (steps below). |
| **I already have the decks** | 1. Install or update [Tsun Language Decks Manager](https://github.com/0Duc0/anki-tools/releases?q=language-decks-manager) (1.0.0 or newer).<br>2. Download the newest [deck update](https://github.com/0Duc0/anki-language-decks/releases/latest) and apply it (steps below). |

The update file of a release always contains everything from the earlier ones, so you only ever need the newest one.

### Complete decks (for new users)

| Deck | File | Notes |
|---|---|---|
| Vietnamese | `vietnamese-deck-2026-11-19.apkg` (16 MB) | 31,852 |
| Japanese | `japanese-deck-2026-11-19.apkg` (102 MB) | 215,615 |
| Chinese | `chinese-deck-2026-11-19.apkg` (571 MB) | 121,085 |

The complete decks contain no review history, no tags and empty personal fields (`PersonalNotes`, `Notizen`, …).

## What the 2026-11-20 updates change

### Vietnamese

| | |
|---|---|
| Notes improved | **22,221** |
| Example sentences added | **44,117** (19,022 words), each labelled with the meaning it shows |
| Wrong examples removed | 634 (the word only appeared inside a longer word, e.g. *thương* in *thương mại*) |
| Meanings re-ordered by real usage | 2,160 words (450 of the 700 most frequent checked by hand) |
| Main meaning (gloss) fixed | 5,862 – e.g. *thương* is “to love; to feel sorry for”, not “long-handled spear”; “synonym of …” and “alternative form of …” replaced by the actual meaning |
| New words | **2,882**: 1,508 from FVDP, 1,180 that only had a Vietnamese definition (English meaning written by hand), 194 place names |

| Before | After |
|---|---|
| ![thương before](screenshots/vn-thuong-before.png) | ![thương after](screenshots/vn-thuong-after.png) |

Production card (English → Vietnamese) with the new context hint, and a new word:

| | |
|---|---|
| ![thương production card](screenshots/vn-thuong-production.png) | ![new word xảy ra](screenshots/vn-new-word-xay-ra.png) |

### Japanese

- Example sentences for **56,115** more words (Tatoeba first, then TED talks, then subtitles), up to three per
  word, labelled with the meaning, with text-to-speech.
- Conjugated forms count: 食べた and 食べない are examples for 食べる.

| | |
|---|---|
| ![気持ち](screenshots/jp-kimochi.png) | ![オーラ](screenshots/jp-aura.png) |

### Chinese

- Example sentences for **59,344** more words; words without any example: 91,225 → 56,432.
- Every example shows Taiwan-standard traditional and simplified characters, the word highlighted in both,
  English, pinyin behind a button and text-to-speech. Existing examples are kept as they were.

| | | |
|---|---|---|
| ![洞窟](screenshots/cn-dongku.png) | ![高興](screenshots/cn-gaoxing.png) | ![答非所問](screenshots/cn-dafeisuowen.png) |

Heisig decks are not touched.

## How to apply an update

1. Install **Tsun Language Decks Manager** (1.0.0 or newer; formerly *Card Redesign*) from its
   [release page](https://github.com/0Duc0/anki-tools/releases?q=language-decks-manager) and restart Anki.
2. Download the update file for your language.
3. *Tools › Tsun Language Decks Manager… › Check for updates* (or *Choose file…* under Advanced), then **Check**. The check
   shows what would change and writes nothing. Apply only the newest file per language: update files are cumulative.
4. **Back up and update**. Anki makes a full backup first. The Vietnamese update takes about 15 seconds.
5. Sync as usual – no full sync is needed.

What is guaranteed:

- Your own fields (`PersonalNotes`, `Notizen`, `Mnemonic`, …) are never written.
- A field you edited yourself is left alone: the update only replaces text that is still exactly what it was
  made from.
- Review history, due dates, intervals, tags, flags and decks of existing cards do not change.
- New words go into the deck you choose in the dialog (default: *99 Dictionary Reference*).
- Applying an update twice changes nothing. *Undo an update…* puts everything back.

Details: [docs/pack-format.md](docs/pack-format.md).

## Sources

Tatoeba, TED2020 and OpenSubtitles (via OPUS) for example sentences; Wiktionary/Kaikki, FVDP, Underthesea,
JMdict and CC-CEDICT for meanings. Licenses and how the sentences are chosen: [docs/sources.md](docs/sources.md).
For personal study only (TED2020 is non-commercial).

## Rebuilding the updates

The pipeline needs copies of the collections (exported from Anki) and the raw corpora. Neither is committed.

```
pip install anki fugashi unidic-lite jieba opencc-python-reimplemented
tools/download_corpora.sh                       # → corpora/
python pipeline/corpora.py vi ja zh            # → data/corpus/<lang>.tsv.gz (cleaned pairs)
export DECKS=/path/to/collections              # vn.anki2, jp.anki2, cn_raw.anki2
export CARD_REDESIGN=/path/to/anki-tools/language-decks-manager/tsun_language_decks

# Vietnamese
python pipeline/vietnamese/scan.py             # sentence evidence per word and meaning
python pipeline/vietnamese/improve.py          # meanings, order, glosses, examples, hints
python pipeline/vietnamese/new_notes.py        # new words
python pipeline/vietnamese/make_pack.py        # → dist/vietnamese-update-<date>.json.gz

# Japanese and Chinese
python pipeline/japanese/examples.py
python pipeline/chinese/examples.py
python pipeline/make_cjk_packs.py              # → dist/japanese-…, dist/chinese-…

python tools/screenshots.py                    # card screenshots (Playwright + Chrome)
```

| Path | |
|---|---|
| `pipeline/corpora.py` | download → cleaned sentence pairs |
| `pipeline/english.py` | English keyword and head-word matching for meaning labels |
| `pipeline/pack.py` | writes update files |
| `pipeline/vietnamese/` | segmentation (`seg.py`), deck reader, scan, improvements, new words; `v8/` is the deck's original builder |
| `pipeline/japanese/`, `pipeline/chinese/` | example sentence selection |
| `data/curated/` | hand-written glosses and meaning order (Vietnamese) |

## License

The code is a personal project, no license granted. The data keeps the licenses of its sources
([docs/sources.md](docs/sources.md)).
