# Trivia Duel

A quick-fire multiple-choice trivia game with a British flavour. Same questions, same clock — the fastest right answer scores the most points.

## Daily Quiz
- 10 hard questions every day, always one from each category plus two extras
- Everyone gets the same questions on the same (UK) day; one attempt only
- Missed a day? Twice a week (Sunday–Saturday) players can catch up on the quiz from yesterday or the day before; it counts for that day and fills the gap in their streak
- Players create a name once; the device remembers them, and they can save to Google to carry their player to other devices
- Leaderboards: Day, Week (Sunday–Saturday), All-time (total points) and Streaks (days in a row); step back through earlier days and weeks
- The weekly winner is announced on the home screen every Sunday
- 1,296 questions kept only for the Daily Quiz; every question goes at least 4 months before it comes round again

## Games
- Live multiplayer with 4-letter game codes, or solo practice
- 479 game questions (316 Hard, 163 Standard) across General Knowledge, Science & Nature, Geography, History, Sport, Maths & Numbers, Words & Language, and Books, TV & Music
- Choose difficulty, category, 5–20 questions and 10–30 seconds per question
- 500 points for a correct answer plus up to 500 more for speed

## Name them all
- A third game type: name as many as you can from a list – 56 lists and over 400 answers
- Categories: Football (19), General knowledge (12), Maths & Science (11), TV, Film & Music (14), or Mixed (at most three football lists per Mixed game)
- Football includes clubs by letter, the 20 Premier League clubs, top-5 Premier League scorers and appearances, Premier League / FA Cup / European Cup winners, World Cup winners and hosts, and England's 1966 team
- Checked December 2026. Each summer, update the club lists (promotion and relegation) and the trophy lists; the top-5 scorers and appearances lists only need checking if an active player nears the top 5
- Type one at a time and press Enter; small spelling slips are accepted, and wrong guesses are shown crossed out
- Up to 10 points a list for the share you find; the whole list scores 10 plus a 5-point bonus
- Players see each other's running count while they type; the reveal shows every answer and how many people found it

## Closest Wins
- A second game type in the lobby: 10 number questions, each with its own picture
- Everyone types a guess and scores out of 10: the closer, the more
- Scaled for magnitude: counts and sizes are judged by ratio (3 times too big or too small scores 0); years score 0 at 100 years out
- Only an exact guess scores 10, plus a 5-point bonus
- The last question counts double, and each player's one ★ golden guess doubles their score
- The answer counts up on the reveal, with everyone's guesses and how far away they were

Runs on Firebase (Firestore collections `trivia_rooms`, `trivia_players`, `trivia_daily`).
