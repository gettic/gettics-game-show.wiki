# Themes

The big screen has ten looks. You pick one per quiz in the quiz editor (Settings, Show, Look).

| Look | Style |
|---|---|
| Big prime-time show | The classic big TV quiz show |
| Modern studio | Graphite LED wall and glass panels |
| Neon arcade | Night grid with neon outlines |
| Christmas evening | Evergreen, gold and cranberry |
| Brutalist | Raw concrete, thick black borders, warning yellow |
| Northern lights | Night sky with an aurora and frosted cards |
| Blueprint | Cyanotype blue grid and technical lettering |
| Art Deco gala | Black and gold, sunbursts and stepped frames |
| Pixel arcade (default) | 8-bit night sky, hard pixel edges and chunky bitmap lettering (Silkscreen, VT323) |
| Chalkboard | A green school slate in a wooden frame, written in chalk (Cabin Sketch, Patrick Hand) |

New quizzes, and quizzes that don't pick a look, use Pixel arcade. The A-D answer colours and shapes are the same in
every look. The host page and quiz editor keep their own
black-and-red look, for easy reading.

## Making your own

Each look is one folder in
[`hub/web/themes/`](https://github.com/gettic/gettics-game-show/tree/main/hub/web/themes). Copy one and change it.
The folder name is the theme's id: letters, digits, `-` and `_` only.

```
hub/web/themes/
  studio/
    theme.json            name, fonts, colours, A-D answers, LED colours, sounds
    theme.css             the look
    background.png        the 1920x1080 background (.png or .jpg)
  _fonts/                 fonts shared by all looks
    saira/
      Saira-VF.ttf
      OFL.txt             the font's licence
```

- **`theme.json`:** the name shown in the editor, the fonts and their licence files, the colours, the A-D answer
  colours and shapes, the buzzer LED colours, and the sound files. A theme can use another theme's sounds, for
  example `../primetime/sounds/buzz.wav`.
- **`theme.css`:** the styles for the show screen. Fonts are loaded with `url(../_fonts/<family>/<file>)`.
- **The background:** `background.png` or `background.jpg`, used by `theme.css`.
- **Fonts:** put each font in its own folder in `themes/_fonts/<family>/`, with its licence (`OFL.txt`) next to it.
  Several looks can use the same font.

After adding a theme, run `python tools/make_editor_files.py` in `hub/`, so the editor's Look list shows it. The
hub tests (`python -m unittest discover -s tests`) check that every file a theme names is really there.
