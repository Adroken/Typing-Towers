# Typing Towers

A touch-typing tutor game for kids. It teaches typing the old-school way: start on the home row and add two keys at a time. A creature-collecting RPG layer gives kids a reason to keep practicing.

The whole game is one self-contained `index.html` file, with no build step and no server. Open it in a browser and play.

## Features

### Lessons (26)
- They start with **F and J** and add two keys per lesson: home row, top row, bottom row, capitals, numbers, punctuation, and number-row symbols, ending with full sentences.
- A color-coded on-screen keyboard and finger-guide hands show which finger presses the next key.
- Stars are earned for accuracy. The next lesson unlocks at the pass mark (85, 90 or 95%, set in Settings).
- Drills use only keys already learned. Early "gibberish" drills become creature names.

### Creature Catch
- Creatures wander a meadow. Type a creature's name to catch it.
- Names are built only from letters the player has learned.
- Every creature looks different. Its look and element come from its name.

### Creature Book and partners
- Collect creatures and choose a partner. Longer names have higher stats, and rare gold creatures get a bonus.
- **7 elements**, set by a name's first letter, each with a special power and type matchups:

| Element | Letters | Beats |
|---|---|---|
| Fire | F R B H | Leaf |
| Water | W A O U | Fire |
| Leaf | L G M P | Stone |
| Storm | S T Z V | Water |
| Stone | D K C Q | Storm |
| Spirit | E I Y | Shadow |
| Shadow | J X N | Spirit |

- Partners earn experience from every correct keystroke anywhere in the game and level up to 10.
- Each partner unlocks 5 moves (Attack, Shield, Heal, Big Attack, Ultimate). Between them, the moves' spells cover the whole keyboard.

### Towers
- 5 towers at 10, 15, 20, 25 and 30 words per minute, with 3 floors each and a boss on floor 3.
- Type the room description against the clock. The share you get right becomes your partner's health for the fight.
- To cast, start typing a spell. Every ready spell's first key flashes.
- Monsters show what they're about to do: gathering power, SLAM, dizzy, hard shell, healing. Shield before slams, and use your ultimate while the monster is dizzy.
- The Mossy Tower coaches every turn. Higher towers leave the planning to the player.
- Word difficulty (Easy, Medium or Hard) is a separate setting, and harder words earn more experience.
- Beating a tower unlocks its speed for replaying easier towers. Beating every tower unlocks a 30 to 90 WPM slider.

### Other
- Multiple player profiles, each with its own stars, creatures and progress.
- Tap-to-type on-screen keyboard for tablets, in portrait or landscape.
- Light and dark mode.

## Playing it

- **Locally:** download `index.html` and open it in any modern browser.
- **Online with GitHub Pages:** in this repo go to **Settings → Pages**, set **Source** to *Deploy from a branch* and **Branch** to `main` with folder `/ (root)`, then save. After a minute the game is live at `https://<your-username>.github.io/<repo-name>/`.

## Saved progress

Progress is saved in the browser's local storage, separately for each device and each website address. Progress made on one copy (for example the Claude artifact, or a local file) does not carry over to the GitHub Pages copy, and progress does not sync between computers.

## Credits

Designed by Adroken for his kids. Built with Claude.
