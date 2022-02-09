## What files to publish

Games created with plink generally include the following files:

- `index.html` this page contains the HTML code for rendering the user interface
- `plink.css` style sheet file for your HTML
- `plink.js` the main library file
- `gameLogic.js` code for your specific game

Most games will also include some sound files, typically in the `/sounds` subdirectory. Of course, you might have added or changed any of these files in the process of creating your game.

To publish your game, simply upload all of these files to a server and share the link to `index.html`, or whatever your main page is called.

## Publishing on itch.io

[itch.io](https://itch.io) is a platform for publishing and playing independent games. You can upload your HTML games to itch.io using [this guide](https://itch.io/docs/creators/html5). 

[Here is an example of a plink game hosted on itch.io.]()

## Running games locally

In general, it is not recommended to play plink games by opening the HTML files directly on your device, as your browser's security policies will likely prevent your game from loading its own audio files. For that reason, plink games currently must be run on a server. During testing, I found it helpful to use a simple local web server like [http-server](https://www.npmjs.com/package/http-server), and you might also.

It should be possible to bundle your code for local playback using a tool like [Electron](https://www.electronjs.org), but I haven't tried it.