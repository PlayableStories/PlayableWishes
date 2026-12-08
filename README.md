# PlayableWishes

https://playablestories.github.io/PlayableWishes/

A digital Christmas card that is a small game. The recipient opens a white envelope, reads your message, plays your game, and at the end finds the charity you chose, with a link to its own donation page.

The envelope is already built. **Your job is the game inside it.**

## Before you code: three questions

1. **Which charity?** Pick one you care about.
2. **What should the person playing feel?** One word or a short phrase.
3. **Which Christmas ritual is one swap away from that feeling?** Wrapping, unwrapping, decorating a tree, an advent calendar, pulling a cracker, filling a stocking, setting a table… change one thing about it so it carries your charity's story.

Sketch it on paper before you prompt.

## The two files you change

| File | What it is |
|---|---|
| `card.config.js` | Charity name, donation link, why it matters, default message, colours |
| `game.js` | The game. Right now it's a blank placeholder. |

Leave `index.html`, `shell.js`, `style.css` and `make-link.html` alone. They're the envelope.

### The one rule for your game

`game.js` must keep a function called `startGame(stage, cardComplete)`:

- draw your game **inside `stage`**
- call **`cardComplete()`** when the player reaches the end

For a small working example, play [Light the Tree](https://playablestories.github.io/PlayableWishes/examples/light-the-tree/) and read its code in `examples/light-the-tree/game.js`.

### A prompt to start with

> Replace the game in game.js with [your game idea]. Keep the function startGame(stage, cardComplete). Draw everything inside stage, make it work with taps on a phone, and call cardComplete() when the game ends. Don't change any other file.

Keep it short: about 1–2 minutes to play, tap only, works on a phone.

## Using an AI coding agent

The rules for AI coding agents live in `AGENTS.md`: which files to edit, the game contract, and how to test. Claude Code reads them through `CLAUDE.md`.

## Testing it

Open `index.html` in a browser. To see a personalised card, add this to the end of the address:

```
?to=Sam&from=Ali&msg=Merry%20Christmas
```

Or open `make-link.html`, fill in the form and copy the link.

If your game loads files from `assets/`, or something doesn't work when opened straight from the folder, run a small local server instead:

```
python3 -m http.server 8000
```

Then open http://localhost:8000/?to=Sam&from=Ali

## Sending it

Host the folder anywhere that serves plain web files, such as **Replit** (Deploy) or **GitHub Pages**. Then use `make-link.html` to make one link per person.

itch.io isn't recommended for this one, because the personalised part of the link may get lost inside itch's embed.

## About the donation

The card never handles money. It only links to the charity's **own** donation page. Put that address in `card.config.js` as `charity.url`.

## Didn't finish tonight?

That's fine. Your game only has to work for one person: the one you send it to. Keep going at home, and share your link with the group when it's ready.
