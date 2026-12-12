# Archivle

A daily guessing game for archive fashion. Each day there is one runway collection to name: Raf Simons, Alexander McQueen, Margiela, Comme des Garçons, Helmut Lang, Dior Homme under Hedi Slimane, Balenciaga under Demna and more.

## How to play

- You get six guesses. Each wrong guess unlocks another clue, up to five.
- Clues 1 to 3 are written for each collection. Clue 4 gives the city and decade, and clue 5 is a photo from the show.
- Each guess is scored on designer, season (SS or AW), year and city:
  - A match turns green.
  - A year within 3 turns yellow, with an arrow pointing toward the answer.
  - A miss turns red.
- After the answer is revealed, a link finds the show on YouTube.

## Modes

- **Daily**: one collection a day, the same for everyone. A new lot drops at midnight, local time.
- **Practice**: random collections, unlimited guesses, and the option to reveal the answer.
- **Streak**: random collections with six guesses each. Keep solving to build your run; one miss ends it.

Stats are kept in your browser's local storage.

## The archive

There are 68 collections, listed in the `ARCHIVE` array near the top of the script in `index.html`. `collections.xlsx` is a copy of that list with fact-check notes; the game file is the source of truth.

To add a collection, add an entry to `ARCHIVE`. The `img` and `video` fields are optional.

```js
{designer:"Raf Simons", name:"Closer", season:"AW", year:2003, city:"Paris",
 icon:"One line describing the show's most iconic image.",
 img:{src:"...", cap:"...", by:"...", lic:"...", page:"..."},
 clues:["vaguest clue", "more specific clue", "most specific clue"]},
```

Adding entries changes the order of future daily lots.

## Credits

Every collection but one has a photo in its final clue, stored in `images/` (Balmain AW16 has none yet). They come from two places:

- **Wikimedia Commons (18 collections):** freely licensed images, copied at 1280px wide. Each is credited in the game with its photographer, licence and a link to its file page.
- **Other sources (49 collections):** runway and press photos whose photographers and licences are unknown, so they carry no credit. Any of them will be removed on request from the rights holder.

The game is a fan project and is not affiliated with any of the designers or houses named.
