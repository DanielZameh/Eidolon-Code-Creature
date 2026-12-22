# Eidolon

A browser code editor with a small canvas creature that reacts to what you write.

![Eidolon running a short script](docs/screenshot.png)

## Features

- Runs JavaScript and prints `console.log` output
- Counts functions, variables, loops and comments, then changes the creature's mood
- Grows through eight stages as the project develops
- Makes sound with the Web Audio API, without audio files
- Saves code, state and history in `localStorage`

## How the code affects it

| In the editor | Reaction |
| --- | --- |
| More than two loops | Busy mood, chaos rises |
| More than three functions | Focused mood, order rises |
| More than two comments | Curious mood |
| An empty editor | Idle mood |

## Good to know

Code runs inside the page with `new Function`. It is not a security sandbox, so only run code you trust.

## License

MIT. See [LICENSE](LICENSE).

## Run it

Open `index.html` in a browser. There is nothing to install or build.

## AI use

This project was built with significant help from AI tools. I came up with the idea, designed the features, tested it and iterated on the results. AI generated or assisted with most of the code.
