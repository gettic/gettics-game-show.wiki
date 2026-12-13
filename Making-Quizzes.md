# Making quizzes

## The quiz editor

Open `http://<hub>/editor/` and log in with the host password. It saves by itself on the hub.

- Make buzz-in, multiple choice A-D, true/false, closest number, picture reveal and picture/sound questions.
- Give a round its own rules and kind (see below).
- Add pictures (big photos are shrunk for the Pi) and short sound clips.
- Every game rule is a setting per quiz, with a sensible default: points, penalties, countdowns, when buzzers open,
  answer times, when the scoreboard shows, and more.
- A live 16:9 preview shows the real show screen.
- Pick the show's look per quiz (see [Themes](Themes)).
- Start from a template: "Mixed quiz night", "Kids' party quiz", "True / false quickfire", "Team quiz night" (2 teams
  with steals; buzz-in with a picture reveal, closest number and a final wager) or "Grand finale" (solo: speed,
  elimination, lightning bonus and a final wager on a number). A template can bring its own picture.
- Download and import quizzes as .zip.
- Deleted quizzes go to the `trash` folder in the hub's data folder, so they aren't lost.

**No hub nearby?** Open `hub/web/editor/index.html` from the
[hub download](https://github.com/gettic/gettics-game-show/releases/latest) (`hub-<version>.zip`) on a PC. Download
the quiz as a .zip and import it on the hub later.

## Closest number and picture reveal

- **Closest number:** the answer is a number, and A-D are ranges ("1959 or less", "1960 - 1964", ..., "1970 or
  more"). Fill them in by hand, press **Make ranges** (4 even ranges around the answer, with the right one in a
  random place), or let the hub make them when the question starts (a setting). Settings group: **Closest number**.
- **Picture reveal:** a buzz-in question that needs a picture and an answer text. Settings group: **Picture reveal**
  (steps, seconds per step, points at the first and last step, pixels or tiles).

Both can also come from the spreadsheet import and the AI quiz maker (see below).

## Kind of round

Open a round in the editor. At the top is **Kind of round**: Normal round, Speed round, Final wager, Elimination
(last one standing) or Lightning bonus. Each kind has its own settings group (clock, bets, lives, pot and so on). How
they play is in [Running a show](Running-a-Show#kinds-of-round). A wager round also lets you give each question a
category, which the screen shows before the bets. The spreadsheet import and the AI quiz maker know every kind.

## Rules for one round

Open a round and use **Rules for this round** to change points, countdowns or what happens after a wrong answer for
that round only. The look, sounds, volume and how players join stay the same for the whole quiz.

## Steal and teams

The buzz-in rule **After a wrong answer: The next in line may steal** and the **Teams** group (2 to 4 teams, names,
colours, how players get a team, how A-D questions score for a team, one try per team) are quiz settings. How they
play is in [Running a show](Running-a-Show).

## From a spreadsheet

Import a CSV file that uses `,` or `;`. Problems are listed per row. Download the template as .xlsx or .csv from the
editor.

Columns (any order): `round`, `round kind`, `type`, `question`, `answer`, `A`-`D`, `correct`, `points`, `time`,
`picture`, `sound`, `category`, `notes`.

- `type`: `buzz`, `choice`, `truefalse`, `number` (closest number) or `picture reveal`.
- **Closest number:** write the number in `answer` (at most 4 decimals). Fill A-D with ranges like `10-20`, `40 or less`, `200 or more`,
  or leave A-D empty to make them.
- **Picture reveal:** write the picture's file name in `picture`, then add the file in the editor.
- `round kind` (normal, speed, elimination, lightning, wager): the first one filled in for a round sets the kind of
  the whole round. `category` is the final wager's category.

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

Both ways can make closest number questions (the "Closest number" chip). Optional buttons add special rounds after
the normal ones: Speed (+10 questions), Elimination (+8), Lightning (+5) and Final wager (+1). They count towards the
limit of 40 questions.

The AI only writes text. Ideas for pictures and sounds go into the host notes.
