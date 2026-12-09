# 🎬 Filmdle

A Bollywood and Hollywood movie guessing game. Start a game whenever you like and guess
movies one after another from emoji and clues.

- **Game types:** 🎬 Quick game (5 movies), 🏆 Full game (10), ❤️ Survival (until you
  miss 3) and 👥 Party (2–4 friends take turns on one screen, with a scoreboard).
- **Cinema:** Bollywood, Hollywood or both. The guess list only shows films from your choice.
- **Era filter:** all movies, or only the 1990s (Hollywood), 2000s, 2010s or 2020s.
- **⏱ Time per clue** (optional): each clue stays for the time you pick (Off, 0:30, 1:00,
  2:00, 3:00, or any time in 10-second steps up to 10:00), then the next clue appears by
  itself. When the last clue's time runs out, the movie is a miss. There's a ⏸ Pause button.
- 6 guesses per movie. Each wrong guess unlocks a new clue and shows comparison tiles.
- **Points:** 100 for the first guess, then 80, 60, 40, 25, 10, plus a 🔥 bonus for
  solving movies in a row. Best score per game type is saved.
- **💡 Hint shop:** spend points you've earned: 15 for the next clue (a bought clue doesn't
  lower the movie's points) or 25 to remove half the letters from the picker (once per movie).
- **⚡ Steal rule (Party, on by default):** if a player misses their movie, the next player
  gets one guess with every clue showing. Right = +50 points. Prices and points are set
  by `HINT_PRICES` and `STEAL_POINTS` near the top of the script.
- 190 well-known Hindi films (2000–2025) and 107 Hollywood films (1990–2025). A movie
  never comes back until you have played every movie in that cinema and era.
- Stats, a share button for WhatsApp, and English / हिंदी.
- Funny filmi sound effects (made in code, with a mute button) and TV-remote controls.

It is just a few files, with no build step and no server code:

| File          | What it is                                         |
| ------------- | -------------------------------------------------- |
| `index.html`  | The whole game: page layout, styles and JavaScript |
| `movies.json` | The Bollywood movies and all their clues            |
| `hollywood.json` | The Hollywood movies, in the same format          |

## Play it on your computer

The game loads `movies.json` with `fetch()`. Browsers block that when you open
a file straight from disk (`file://...`), so start a tiny local web server in
this folder instead:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000> in your browser.

## Add a new movie

Open `movies.json` (Bollywood) or `hollywood.json` (Hollywood) and add a new entry
inside the `[ ... ]` list. Put a comma after the entry before it. Every field is required:

```json
{
  "id": "swades",
  "title": "Swades",
  "altTitles": ["Swades: We, the People"],
  "year": 2004,
  "director": "Ashutosh Gowariker",
  "leadActors": ["Shah Rukh Khan", "Gayatri Joshi"],
  "genres": ["Drama"],
  "emojiPlot": [
    ["🧑‍🚀", "a NASA scientist"],
    ["🇮🇳", "returns to India to find his old nanny"],
    ["🏡", "he stays on in her village"],
    ["💡", "and helps it make its own electricity"]
  ],
  "song": "Yeh Jo Desh Hai Tera",
  "funFact": "Shah Rukh Khan plays a NASA scientist who returns to an Indian village and helps it build its own power supply."
}
```

| Field        | Rules                                                                                     |
| ------------ | ----------------------------------------------------------------------------------------- |
| `id`         | Unique, lowercase, dashes only. Never change it later (saved games use it).               |
| `title`      | The main title, as shown in the game.                                                     |
| `altTitles`  | Other spellings or short forms people might type (`"DDLJ"`). Can be `[]`.                 |
| `year`       | Release year as a number, no quotes.                                                      |
| `director`   | Spell it **exactly** like other movies by the same director, or the ✅ tile won't match.  |
| `leadActors` | Most important actor first (the first two become the initials clue). Same spelling rule. |
| `genres`     | One or more of: Action, Adventure, Animation, Biography, Comedy, Crime, Drama, Family, Fantasy, Historical, Horror, Musical, Mystery, Romance, Satire, Sci-Fi, Sports, Spy, Thriller, War. |
| `emojiPlot`  | 3–5 `["emoji", "what it means"]` pairs that tell the story in order. Players see only the emoji; the meanings are shown after the game. |
| `song`       | The **title** of one famous song. Never lyrics.                                           |
| `character`  | Use this **instead of** `song` for a film without a famous song (most Hollywood films): a famous character's name that doesn't give away the title. |
| `funFact`    | One sentence, written in your own words.                                                  |

To use a new genre, also add its Hindi name to `GENRE_HI` in `index.html`.

**Content rules:** no posters, stills or other images from the films, no
dialogue quotes, no song lyrics. Only song titles, and facts written by us.

**Check before you publish:** paste the file into <https://jsonlint.com> to catch
a missing comma, and double-check the year, director and cast.

New movies show up in games straight away, no other change needed.

## Play on a Fire TV

### Best: the Filmdle app (`firetv/`)

A tiny Android TV app that shows the game full-screen. Inside the app the remote
works like any TV app: **arrows** move, **OK** selects, **Back** closes popups.
The app loads the live website, so new movies and fixes appear without reinstalling.

Install it from your Mac over Wi-Fi (one-time setup on the TV: **Settings → My Fire TV →
About**, press OK on the device name 7 times, then **Developer options → ADB debugging: ON**;
find the TV's IP under **About → Network**):

```bash
brew install --cask android-commandlinetools openjdk@21
```

```bash
cd firetv && JAVA_HOME=$(/usr/libexec/java_home -v 21) ANDROID_HOME=/opt/homebrew/share/android-commandlinetools ./gradlew assembleDebug
```

```bash
adb connect 192.168.1.232:5555 && adb install -r firetv/app/build/outputs/apk/debug/app-debug.apk
```

Replace the IP with your TV's. On macOS 15+, if `adb connect` says "No route to host",
allow your terminal app in **System Settings → Privacy & Security → Local Network** and
restart it. Filmdle then appears under **Apps** on the Fire TV home screen.

How to play with the remote: pick a game on the start screen with the arrows and **OK**.
Then arrows to a letter, **OK** (jumps to its movies), arrows to a movie, then **OK twice**
(once to choose, once to guess). After each movie, **OK** goes to the next one.
**Back** returns to the start screen; from there, Back leaves the app.

### Without installing: the Silk Browser

1. On the Fire TV, open the **Silk Browser** (install it from the Appstore if it's missing).
2. Type the game's address, for example `abdulfaiz123.github.io/filmdle`, and bookmark it.
3. In Silk the remote moves an **on-screen pointer** and **OK** clicks. No typing needed:
   the **Choose from a list** picker opens by itself on a Fire TV. Click a letter,
   then click a movie **twice** (once to choose it, once to guess).

Silk never sends arrow-key presses to web pages (only pointer moves and clicks), which
is why the app above is the nicer way to play.

On big screens the game shows two columns (clues on the left, guesses on the
right), and on a 1080p TV browser everything is zoomed up so it can be read from the sofa.

## Sounds

All sounds are made by code with the Web Audio API (section 11 of the script),
so there are no audio files and no film music. A wrong guess plays a dramatic
TV-serial "dhin dhin dhiiin", a win plays a dhol beat and a happy tune, and a loss
plays a sad trombone. The 🔊 button in the header turns them off.

## Publish on GitHub Pages (free)

1. Create a new **public** repository on <https://github.com/new>, for example `filmdle`.
2. Upload `index.html`, `movies.json` and `README.md`: on the repository page click
   **Add file → Upload files**, drag them in, and click **Commit changes**.
   Or from this folder in a terminal:

   ```bash
   git init && git add . && git commit -m "Filmdle" && git branch -M main
   ```

   ```bash
   git remote add origin https://github.com/YOUR-USERNAME/filmdle.git && git push -u origin main
   ```

3. In the repository go to **Settings → Pages**. Under *Build and deployment*
   choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. Wait a minute or two. Your game is live at
   `https://YOUR-USERNAME.github.io/filmdle/`.

To update it later, edit the files and upload or push them again. GitHub Pages
redeploys by itself.

## How it works (short version)

- **Three screens:** the start screen, the play screen and the game-over screen.
  The `screen` variable says which one is showing, and `renderAll()` draws it.
- **A game ("session")** remembers the game type, the players and their scores,
  how many movies were played and the lives left. After each movie, `finishMovie()`
  adds up the points and `goNext()` starts the next movie or ends the game.
- **No repeats:** every movie you get is added to a "seen" list on your device.
  New movies are drawn only from ones you haven't seen; when a whole era is used
  up, that era starts over (`drawMovie()` in section 4).
- **Points and the 🔥 bonus** are set by `POINTS` and `STREAK_BONUS` near the top
  of the script, so they're easy to tweak.
- **Saving:** stats, best scores, the "seen" list and your settings are stored in
  your browser's `localStorage`. Nothing is sent anywhere.
