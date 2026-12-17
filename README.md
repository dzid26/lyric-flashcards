# Lyric Flashcards

Learn Portuguese from song verses. Each card is one lyric phrase with an
English translation, a Polish translation, a word-by-word breakdown, a slang
note, and a Brazilian vs European Portuguese note. The green button plays a
10-second YouTube clip starting exactly at the verse.

Plain HTML/CSS/JS, no build step, no backend, no dependencies.

## Run locally

The app fetches deck JSON files, so it needs to be served over HTTP (opening
`index.html` as a `file://` URL will not load the decks):

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy to GitHub Pages

1. Push this repo to GitHub with `main` as the default branch.
2. In the repo settings, under **Pages**, set the source to
   **GitHub Actions**.
3. Every push to `main` deploys via `.github/workflows/pages.yml`.

No database or server is needed: the site is fully static.

## Decks

Cards live in JSON files under `decks/`. The app fetches `decks/index.json`
(the manifest), then loads every deck listed there and merges the cards. When
more than one deck is present, a deck selector appears at the top.

To add a deck:

1. Create `decks/my-deck.json` in the format below.
2. Add it to the manifest:

   ```json
   {"decks": [
     {"file": "brazilian-slang.json", "name": "Brazilian slang"},
     {"file": "my-deck.json", "name": "My deck"}
   ]}
   ```

Deck format:

```json
{
  "name": "Brazilian slang",
  "description": "Optional description.",
  "cards": [
    {
      "phrase": "Assim que a mágica acontece",
      "translation": "That's how the magic happens",
      "polish": "Tak właśnie dzieje się magia",
      "breakdown": "assim = like this, so · que = that · a mágica = the magic · acontece = happens",
      "slang": "Everyday phrase, no slang — very reusable.",
      "brpt": "Same in 🇧🇷 and 🇵🇹.",
      "artist": "Duquesa",
      "song": "Primeiro de Maio (Gostosas Inteligentes)",
      "timestampSec": 20,
      "spotifyUrl": "https://open.spotify.com/track/4vSYqKdXDXmSgbJYpeZRM2",
      "youtubeUrl": "https://www.youtube.com/watch?v=_lns_AXKCYg",
      "sourceUrl": "https://www.letras.mus.br/duquesa/primeiro-de-maio-gostosas-inteligentes/print.html"
    }
  ]
}
```

Field notes:

- `timestampSec` — where the verse starts in the song, in seconds. The
  YouTube clip seeks there and plays 10 seconds. Pick a YouTube video whose
  timing matches the track (auto-generated "Topic" audio usually does).
- `timestampApprox: true` — optional, marks an approximate timestamp.
- All fields except `phrase` are optional; missing pieces are simply not
  shown, and a card without `youtubeUrl` has its play button disabled.

You can also add single cards from inside the app (**+ Add**); those are
stored in your browser only.

## How studying works

- **Show translation** counts as "don't know" for that card.
- **Next card** just moves on — no effect on statistics.
- **✗ Hard / Okay / ✓ Easy (Hard resets level, Okay +1, Easy +2)** grade explicitly and override the
  peek grade. Nothing double-counts.
- Each card has a level (the 5-bar meter): known moves it up one bar,
  don't-know resets it to empty, 5 bars is mastered.

## Progress storage

Progress (level, known/unknown counts, last reviewed) and cards added in the
app are stored in the browser's `localStorage`. That means they are per
browser/device, they do not sync, and clearing site data deletes them. There
is no account and nothing leaves your device.

## Spotify note

The Spotify player is the standard embed, which for most visitors plays a
short preview clip from partway into the song — it is **not** a verse
player and cannot seek to the lyric. The YouTube clip is the verse player;
Spotify is there as a preview and a link to the full track. Full-track
embeds only work in desktop Chrome/Edge with a Premium session and
third-party cookies allowed; on mobile they fall back to preview even when
logged in.

## License

MIT — see [LICENSE](LICENSE).
