# Cheese Thief — mobile prototype

A pass-the-phone prototype of a social-deduction game inspired by the board game *Cheese Thief* (Jolly Thinkers). 4–8 players share one phone.

Single-file web app: open `index.html` in a mobile browser.

## Flow (narrator-driven)
Home → New game → Role & dice reveal (pass the phone) → **Night** → **Day** → Secret vote → Result.

Night and Day are one continuous cinematic scene run by a narrator (Game Master): a big animated clock, moonlight, sleeping mice that wake up when their hour is called, the cheese flying to the thief, followers being chosen, and a sunrise. No text reports: what each awake mouse sees is on the stage, the way it would be at a real table.
The narrator speaks with the Web Speech API when a Persian voice is installed on the device, and always shows subtitles.
The scene layer (`Stage`) is isolated so it can later be replaced by a real 3D scene.
Also: rules guide, settings, history, stats, achievements.

## Rules implemented
Sleepyheads, Cheese Thief, Followers (5+ players), 4-player two-dice variant, optional Fall Mouse (6+).

## Optional (Settings; off/on never changes the rules)
Background music, sound effects, history, player stats, achievements, custom discussion time and hour-announcement speed.

## Privacy / technical
- Secrets are shown only on the owner's turn; the screen is covered when the app is hidden or Back is pressed.
- Votes stay hidden until the end.
- The game state is saved to `localStorage` so an accidental close can be resumed.
- This only prevents accidental reveals; a player can still memorize or screenshot.

Note: the name, artwork and rule text of the original game belong to its publisher. Get a license or rename before any public release.
