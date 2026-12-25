# Makeruna! Makendou (SNES) – English translation

Fan patch that translates **Makeruna! Makendou** (Datam Polystar, 1993, Super Famicom) into American English, straight
from the Japanese script. The original art, voices and story stay: this is not *Kendo Rage*, the US version.

| Original | This patch |
|---|---|
| ![Japanese title](screenshots/00_title_japanese.png) | ![English title](screenshots/01_title.png) |

> [!WARNING]
> **Don't load save states made with the Japanese game or with an older patch.** Start the game from power on.

## Features

- The story, the scenes between rounds, every ending and the speech balloons are in English.
- The title logo, round titles, SPIRIT, LIFE, BOSS and the IPPON! sign were drawn again in English.
  The logo keeps the flame, the angry eyes and the bamboo sword of the original.
- **Small English subtitles for the Japanese voices**, drawn by the game itself, in the sound test too.
- Signs in the scenery are in English: BUS, DEAD END, the station, the noodle shop...

| Story | Round titles |
|---|---|
| ![Story](screenshots/02_story.png) | ![Round 2](screenshots/03_round.png) |
| **Speech balloons** | **Scenes between rounds** |
| ![Balloon](screenshots/04_balloon.png) | ![Mai](screenshots/05_scene.png) |
| **Voice subtitles** | **IPPON!** |
| ![Makendo!](screenshots/06_subtitle.png) | ![Ippon](screenshots/07_ippon.png) |

## Quality of life

Small extras that the original game does not have:

- **CHEATS page** in CONFIGURATION, with no codes to enter. Everything goes back to normal when the game is turned off.
- **MANIAC**, the secret difficulty, is always in LEVEL.

| Option | What it does |
|---|---|
| SPEED | NORMAL, FAST or TURBO: Makendo runs faster |
| DAMAGE | NONE: hits do not take life away |
| LIVES | INF: you never lose a life |
| SPIRIT | INF: the gauge is always full for the Kendo Cannon |
| POWER | SELECT: the Select button changes your power (blue, green, red) |
| ROUND | 1 to 7: the round you start on |

![Cheats page](screenshots/08_cheats.png)

## Mistakes of the original, fixed

- In the credits picture, a small piece of Makendo's skirt was missing.
- The credits said "Executive Produce", "Assistant Produce" and "Sound Compose". Now they say Executive Producer,
  Assistant Producer and Sound Composer.

![Credits](screenshots/09_credits.png)

## Download and patching

Download the zip from [Releases](../../releases) or take the files from the `patches` folder. No game is provided.

1. You need `Makeruna! Makendou (Japan).sfc` (No-Intro, no copier header).
2. Apply `Makeruna Makendou (English) v1.0.2.bps` with Floating IPS (flips), beat or Rom Patcher JS. Always patch the
   original Japanese ROM, not one already patched.
3. Use an accurate emulator, such as Mesen or bsnes.

| ROM | Size | CRC32 | MD5 | SHA-1 |
|---|---|---|---|---|
| Before (Japanese) | 1,048,576 | BB95BC9F | 3622f0addec34c601c18d9e65c422995 | ea0d895a6830df5195f489bfda0727c44ffc2c2c |
| After (English) | 2,097,152 | D8A63305 | 28e694e8a82cc604c686a07e6a8aa116 | 65a79c7b2323f5c538fb5c4f5adeef1620f7ff3e |

The zip has a README with the instructions and a text with all the cheats and secrets.

## Secrets

The original game's own button codes still work: round select, MANIAC and four pause codes. They are listed in
[the cheats and secrets text](patches/Makeruna%20Makendou%20-%20cheats%20and%20secrets.txt).

<details>
<summary>How the endings work (spoilers)</summary>

The ending depends on the clock in the game when you finish round 7:

- Before 8:45: she gets to school on time. The best ending.
- 8:45 to 9:00: she slides in at the last second (2 different texts).
- After 9:00: the gate closes on her (4 different texts).

NORMAL, HARD and MANIAC also show a parade of all the enemies before the credits and, if you make it by 9:00, one more
scene after them.

</details>

## About the ROUND 2 title

"Super Enka! Do You SEA Japan!?" is not a typo, it is a pun. *Enka* is a kind of sentimental Japanese song about lost love,
the sea and the cold, and the boss of this round is an enka singer. The Japanese title asks "Is this Japan?" with words
that also sound like "Sea of Japan", the snowy coast where the round takes place. SEA instead of "see" keeps the joke.

## Known issues

- **Not tested on a real console.** If you try it on one, please open an [issue](../../issues) and say how it went.
- The voices are short and were understood by ear and with an automatic transcription, so a subtitle may be off.
- A few marks in the scenery too small to be letters (timetables, ticket machines) stay as they were.

## How it was made

* The texts were taken out of the game, translated and put back, with new letters. The logo and signs were drawn again.
* The subtitles and the CHEATS page are small new programs inside the game.
* Made with the help of **AI** (Claude, by Anthropic): translation, changes to the program and tools. No Japanese speaker
  has checked the translation, so there may be mistakes. If you find one, please open an [issue](../../issues) with a
  screenshot.
* Played from start to finish on EASY, NORMAL, HARD and MANIAC.

## Credits

- **Ivan Ferrel**: idea, direction and playtesting.
- Made with the help of AI (Claude, by Anthropic): translation, hacking and tools.

## Legal

Unofficial, free, non-commercial fan patch, not affiliated with Datam Polystar. Makeruna! Makendou is (c) 1993 Datam
Polystar. The game is not included: you need your own copy. Please don't sell this patch and don't share patched ROMs.
