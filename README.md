# LEX

A browser-based vocabulary game: a word appears in one language and you pick its translation from two options before the timer runs out.

Personal project, published under the ANYTECH name in the page metadata, from about 2017-2018: it uses Material Design Lite 1.3.0 and the bundled ResponsiveVoice header says 2015-2018.

The repository holds two versions side by side. `1.0/` is the playable game. `2.0/` is an unfinished redesign: mostly static screens plus admin forms.

## What it does

### Version 1.0 (`1.0/`)

- **Language pair**: the player picks "I speak..." and "I want learn..." from languages loaded from the database. An image mode shows pictures (`images/lexicons/*.png`) in place of written words.
- **Theme**: an optional category filter. Only categories with more than 15 words for the chosen language pair are offered.
- **Round**: `php/buscaPalavra.php` returns a batch of 1,000 questions. Each has the prompt word, the correct translation and one wrong option. The wrong option is either a word that sounds similar (MySQL `SOUNDS LIKE`) or another word from the same category.
- **Timer and difficulty**: Easy, Medium and Hard give 8, 5 or 3 seconds per answer and 15, 20 or 25 points per hit. Every 30 consecutive hits the time limit gets shorter.
- **Lives**: you start with 3 hearts, and every 100 hits gives you one more.
- **Voice and feedback**: a countdown and the words are spoken with ResponsiveVoice text-to-speech. The game vibrates on mistakes if the device supports it. Sound and vibration can be turned off.
- **Ranking**: at game over, `php/savePoints.php` shows the top 3 with the player's position and saves their name and score. `php/top10.php` shows a Top 10.
- **Settings and record**: the language pair, theme, difficulty, sound, vibration and personal record are kept in `localStorage`.
- **Installable page**: `manifest.json` sets up a standalone, landscape web-app install. `index2.php` is a promo page that asks mobile users to add LEX to their home screen.
- **Access log**: every visit to `index.php` or `index2.php` writes the URL, a timestamp and the visitor's IP address to the `lx_access` table.

### Version 2.0 (`2.0/`, incomplete)

- Screen mockups: `startScreen`, `loginScreen` (including a "Login With Facebook" button with no code behind it), `gameModes`, `profileScreen`, `rankingsScreen` and `settingsScreen`.
- Game modes: `traditionalMode` (plus the variants `traditionalMode2` and `traditionalModee`), `thematicMode` and `countdownMode`. These pages load jQuery from, and post to, a hard-coded remote URL on `anytech.com.br`, not to local files.
- Admin forms: `cadastrarPalavra.html` and `cadastrarTraducao.html` are wired to PHP endpoints that use PDO prepared statements. `cadastrarIdioma.html` and `cadastrarTema.html` have no backend. `php/cadastrarPalavra.php` hard-codes the theme id to `7`.

## Tech stack

- PHP with `mysqli` (1.0 game endpoints) and PDO (admin endpoints). No framework.
- MySQL.
- HTML, CSS and JavaScript. jQuery 1.2.2 in `1.0/js/jquery.js` (2.0 loads jQuery from the remote server).
- Material Design Lite 1.3.0, bundled and also loaded from `code.getmdl.io`, plus Google Material Icons.
- ResponsiveVoice JS 1.5.10 for text-to-speech.

## Running locally

Running it locally takes some setup, and the database is not included.

1. Serve `1.0/` with PHP and Apache (or `php -S localhost:8000 -t 1.0`). It is old code: `utf8_encode`/`utf8_decode` are deprecated in PHP 8.2, so PHP 7.x is the safer choice.
2. Create a MySQL database. The connection details are written into each PHP file: `index.php`, `index2.php` and most files in `php/`. They point to a remote host, with `***REMOVED***` in place of the user and password. Change them to your local values.
3. Create the tables. There is no schema file. The queries need roughly:
   - `lx_language (id_language, nm_type, nm_language, cd_parameters)`. `nm_type` is a short language code such as `br` or `en`, and it is also used as a column suffix in the next two tables.
   - `lx_word (id_word, word_<code> ...)`: one column per language. `id_word = 1` is skipped.
   - `lx_category (id_category, category_<code> ...)` and `category_word (id_word, id_category)`.
   - `lx_ranking (id, nm_player, qt_points, date)` and `lx_access (id, url, date, ip)`.
   - For the 2.0 admin forms: `tb_lx_idioma`, `tb_lx_tema_palavra`, `tb_lx_palavra` and `tb_lx_traducao`.
4. Fill in words. The image mode expects a PNG in `1.0/images/lexicons/` whose name matches the Portuguese word (`word_br`).

## Project structure

```
1.0/
  index.php        game (single page, inline JS) + access log
  index2.php       "add to home screen" promo page
  manifest.json    web app manifest
  php/             game endpoints (questions, languages, categories, ranking) and admin endpoints
  js/              jQuery, ResponsiveVoice, small XHR helper
  css/             game styles, Material Design Lite
  images/          logo, mode artwork, ~100 picture cards in lexicons/
2.0/
  *.html           redesigned screens and admin forms (unfinished)
  php/             admin endpoints (PDO)
```

## Notes

- Legacy code with no tests, no build step and no dependency manager.
- The database schema and data are not in the repository.
- The game endpoints build SQL by string concatenation from request input, so they are open to SQL injection. Only the PDO admin endpoints use prepared statements.
- The two database designs (`lx_*` and `tb_lx_*`) were never reconciled.
- The access log stores visitor IP addresses.
- The Impact font file is not included, because it is not freely redistributable; the styles fall back to the fonts installed on the system. ResponsiveVoice is licensed separately by its vendor (see responsivevoice.org/license).
