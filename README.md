<h1 align="center">Mystery Maze</h1>

<p align="center"><a href="https://mystermaze.vercel.app/"><strong>Live demo</strong></a> · <a href="#scoring">Scoring</a> · <a href="#architecture">Architecture</a> · <a href="#local-setup">Local setup</a> · <a href="https://github.com/tusharbanga">Tushar Banga</a></p>

<h3 align="center">A campus treasure hunt where teams solve riddles, find real locations and race up a live leaderboard.</h3>

<p align="center">Digi Week 2025 · J.C. Bose University of Science and Technology, YMCA<br>Next.js · JavaScript · Firebase Firestore · Vercel</p>

![Mystery Maze riddle challenge](assets/4.png)

## How to play

1. The team leader signs in with the team's registered details and opens the maze.
2. Read the clue, work out which campus location it describes and visit the spot to find the answer.
3. Submit an answer. Each incorrect guess reduces the points available for that riddle. After five misses, the team moves on with zero points for that clue.
4. Follow the elapsed time and live scores. The game saves partial attempts as well as completed riddles so a team can resume its round.

The live demo opens the event site. Playing a round requires a registered team.

## Scoring

A team that solves its first clue immediately and its second on the third try earns **16 points**.

| Correct on attempt | 1 | 2 | 3 | 4 | 5 |
| --- | ---: | ---: | ---: | ---: | ---: |
| [Game calculation](public/riddles.html) | 10 | 8 | 6 | 4 | 2 |
| [Published rules](public/rules.html) | 10 | 8 | 6 | 2 | 1 |

The fourth and fifth attempts differ between the rules and the implementation. Organizers should settle those values before the next competition.

## Architecture

```mermaid
flowchart TD
    Entry[Next.js entry page] -->|Redirect| Home[Event home]
    Home --> Rules[Competition rules]
    Home --> Login[Team login]
    Login -->|Registered team| Game
    subgraph Browser[Game page in the browser]
        Game[Riddle and elapsed timer] --> Check[Compare submitted answer]
        Check -->|Retry available| Game
        Check -->|Solved or out of attempts| Score[Calculate points]
        Score -->|Next clue| Game
        Board[Live leaderboard]
    end
    subgraph DB[Cloud Firestore]
        Questions[(riddles)]
        Progress[(progress)]
        Teams[(teamScores)]
    end
    Login -->|Look up team| Teams
    Questions -->|Clues| Game
    Questions -->|Answer| Check
    Game <-->|Resume and save attempts| Progress
    Score -->|Update total| Teams
    Teams -->|Live score updates| Board
```

[Next.js](pages/index.js) redirects visitors to [the event home](public/main.html). The [game page](public/riddles.html) reads Firestore directly and calculates points in the browser. For a competitive deployment, move answer checks and score updates to a trusted backend.

<details>
<summary>Original architecture and project structure</summary>

![System architecture](assets/1.png)

![Repository structure](assets/2.png)

</details>

## Screenshots

| Team login | Competition rules |
| --- | --- |
| ![Team sign-in form](assets/3.png) | ![Rules and scoring instructions](assets/5.png) |

## Local setup

Install Node.js 22 and npm, then run the following commands.

```bash
git clone https://github.com/tusharbanga/mysterymaze.git
cd mysterymaze
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000). The home page redirects to `/main.html`.

### Run a test round

Use a separate Firebase project for development. Update the Firebase configuration in [login.html](public/login.html) and [riddles.html](public/riddles.html) before submitting test data.

| Firestore collection | Role |
| --- | --- |
| `teamScores` | Stores team records and totals. Login looks up the document by roll number. |
| `riddles` | Supplies each clue and its expected answer through the `question` and `answer` fields. |
| `progress` | Keeps partial attempts and solved riddles for each team. |

Register a test team and add sample riddles. Try an incorrect answer, reload to check that the attempt persists, then solve the clue and check the score in a second browser window.

For a production build, run `npm run build` followed by `npm start`.
