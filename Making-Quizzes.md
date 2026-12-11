# Making quizzes

## The quiz editor

Open `http://<hub>/editor/` and log in with the host password. It saves by itself on the hub.

- Make buzz-in, multiple choice A-D, true/false and picture/sound questions.
- Add pictures (big photos are shrunk for the Pi) and short sound clips.
- Every game rule is a setting per quiz, with a sensible default: points, penalties, countdowns, when buzzers open,
  answer times, when the scoreboard shows, and more.
- A live 16:9 preview shows the real show screen.
- Pick the show's look per quiz (see [Themes](Themes)).
- Start from a template: "Mixed quiz night", "Kids' party quiz" or "True / false quickfire".
- Download and import quizzes as .zip.
- Deleted quizzes go to the `trash` folder in the hub's data folder, so they aren't lost.

**No hub nearby?** Open `hub/web/editor/index.html` from the
[hub download](https://github.com/gettic/gettics-game-show/releases/latest) (`hub-<version>.zip`) on a PC. Download
the quiz as a .zip and import it on the hub later.

## From a spreadsheet

Import a CSV file that uses `,` or `;`. Problems are listed per row. Download the template as .xlsx or .csv from the
editor.

## With AI (optional)

Everything works without AI. If you want help writing a quiz, "Make it with AI" in the editor has two ways:

- **Copy and paste, with any AI chat:** pick a topic, the number of questions and rounds, the language, the players
  and the kinds of questions. The editor writes an instruction to copy into any AI chat. Paste the answer back (or
  import it as .csv). It's checked like a spreadsheet import, with a fix-up message to send back to the AI.
- **One step, with your own Anthropic API key:** save the key in the host page's "AI quiz maker" card. Then the editor
  makes a draft quiz directly.
  - The key is kept only on the hub, never in downloaded quizzes. You can remove it.
  - Use is billed to that Anthropic account.
  - It needs internet, through a LAN cable in the hub.

The AI only writes text. Ideas for pictures and sounds go into the host notes.
