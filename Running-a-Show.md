# Running a show

## Getting going

1. Switch on the hub. It makes its own Wi-Fi, `GameShow-XXXX`.
2. The hub's small 2" screen shows the Wi-Fi password, the host password and the host page address,
   `http://192.168.4.1`.
3. Join the Wi-Fi with your phone and open the host page. Log in with the host password.
4. The big screen (HDMI) shows the lobby. Players press their buzzer to join, and you type their names.
5. Pick a quiz and run the show from your phone.

`http://192.168.4.1/` offers the host page, the quiz editor and the big screen. If the Wi-Fi fails, plug in a LAN
cable: the hub is then `gameshow.local`, and its address is on the small screen.

## Question types

| Type | How players answer |
|---|---|
| Buzz-in | First to press the big button gets to answer |
| Multiple choice | Everyone picks A, B, C or D |
| True / false | Two of the A-D keys (A = true, B = false by default) |
| Picture / sound | Any of the above, with a picture or a short sound clip |
| Closest number | A-D are number ranges (e.g. "1960 - 1964"). The right range scores in full, a range next to it scores a part (50 % by default). The big screen shows the number and lights the right range |
| Picture reveal | A buzz-in question with a picture that starts as big blurry pixels (or covered tiles) and gets sharper step by step. The earlier the buzz, the more points (1000 down to 200 by default) |

## Kinds of round

Every round is a normal round unless the quiz says otherwise. In the quiz editor, open a round and pick its
**Kind of round** (see [Making quizzes](Making-Quizzes#kind-of-round)).

| Kind | How it plays |
|---|---|
| Speed round | One clock for the whole round (90 s by default). Each question has a short time (8 s) and fixed points (300). The answer shows for 2 s, then the next question comes by itself. Buzz-in questions nobody buzzes are skipped. When the clock runs out, the round ends. Pause stops the clock |
| Final wager | Before each A-D question the screen shows only the category, and everyone bets part of their score with A-D (10 / 25 / 50 % / all in by default). Bets stay secret until the reveal; you see them on the host page. Tap **Show the question**. Right = plus the bet, wrong or no answer = minus the bet |
| Elimination (last one standing) | Everyone starts with 3 lives. A wrong answer costs a life; at 0 a player is out (buzzer dark). The last one standing wins bonus points (500). If everyone left would be out at once, nobody loses a life. On the host page: - / + lives per player and **Bring back** |
| Lightning bonus | One player (the leader, or the one you pick) plays alone. Tap **Start the bonus**. Quick questions (6 s each, at most 5): the first right answer puts 200 in the pot and each right answer after it doubles it. A wrong answer or no answer ends it and the pot is lost (setting: kept). Buzz-in questions are answered out loud and you judge them |

Lives and the pot survive a hub restart.

## Steal points

Under **After a wrong answer**, pick **The next in line may steal**. The next player in line answers at once for a
part of the points (50 % by default). Steal settings: the share of the points, how many players may try, the
countdown, and minus points for a wrong steal. If nobody is in line, the buzzers open and the first to buzz may steal.

## Team play

In the quiz's **Teams** settings, choose 2 to 4 teams (0 = everyone plays alone, the default).

- **Getting a team:** you put players in teams (new players go to the smallest team), or players press A-D in the
  lobby, where the keys light up in the team colours.
- **Scoring A-D questions:** the team gets the members' points added up, their average, or the best member's.
- **One try per team:** after a wrong buzz-in answer the whole team sits out. The next in line and a steal always go
  to another team.
- **On the big screen:** the lobby in team columns, players grouped by team, team points after a reveal, and a team
  scores board. Each buzzer's glow band shows its team colour.
- **On the host page:** tap a player's team to move them, **Shuffle teams**, and team scores with -100 / +100.

Teams work with buzz-in, steal, multiple choice, true/false, closest number and picture reveal. In a final wager the
team bets and answers together (or each player bets alone, a setting). In elimination the last team standing wins.

## The host page

- Choose a quiz, or resume a saved game.
- Name players as they press to join. Tap a player to change their points or name.
- Big **Right / Wrong / Reveal / Skip** buttons. Skip and New game need a second tap.
- A bottom bar with Pause, Mute and the next step.
- You see the answer and your notes. Sound questions get a "Play the sound again" button.
- A buzzers list with battery and signal. "Blink" helps you find a buzzer. "Test" runs a signal test (see below).
- Open or close **pairing** for new buzzers here.
- Clear banners if the radio or the connection to the hub drops.

### Signal test

Under **Buzzers & batteries**, each buzzer has a **Test** button. It checks the radio link to that buzzer:

- the live signal in dBm (average and lowest, every second, with newer hub radio firmware)
- what the buzzer hears from the hub
- the percentage of messages lost
- a summary for the whole test

Walk to the far end of the room with the buzzer to see if it still works there. You can't run it during a question.

## Fair buzz-in

- Every press is sent until the hub confirms it, and it's never counted twice.
- The hub radio stamps each press with its time, and the hub decides who was first.
- Once a winner is announced, it stays. If a press was made earlier but arrived late, it goes first in "next in line",
  and the host page marks it "pressed first, arrived late".

## Keyboard or presenter remote

You can also drive the big screen with a keyboard or a presenter remote:

| Key | Does |
|---|---|
| Space, Enter, Page Down, Right arrow | Next step |
| R / W | Right / wrong |
| O | Open the buzzers |
| A | Reveal the answer |
| X | Skip |
| S | Scoreboard |
| L | Lobby |
| P, B or . | Pause / resume |
| M | Mute |

## Switching the hub off

In the host page's **Hub** section, tap **Switch off**, then tap again. Wait about 20 seconds, until the show screen
is black and the hub's green light has stopped blinking. Then unplug it. Quizzes and the game are saved.
