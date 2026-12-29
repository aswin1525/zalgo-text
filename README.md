# Zalgo text generator

Type normal words, get glitchy, cursed text to copy and paste. One HTML page, with nothing to install.

## Run it

Download the folder and open `index.html` in a browser. It also works offline, with plainer fonts.

## What it does

- **Strength** from 1 to 50, with four presets.
- **Marks** above, through or below the letters.
- **Phone-safe** marks: only everyday accents, for phones that show rare marks as boxes.
- **Make it fit**: thins the marks to fit an X post (280), a Discord message (2,000) or an Instagram bio (150).
- **Reroll** gives the same words a new look. Otherwise letters keep their marks as you type.
- **Remove glitch** cleans Zalgo text that you paste in.
- Emoji are left alone, and joined letters such as Tamil நி stay whole.

Your text is made inside the page and isn't sent anywhere. The browser remembers your last text and settings.

## How it works

Zalgo text is normal text with Unicode combining marks (accents that draw on top of the letter before them) added after each letter. The page splits the text into whole letters with `Intl.Segmenter`, then gives each one a random stack of marks. The randomness is seeded per letter, so a letter's marks change only when you reroll, change the settings or edit the text before it.
