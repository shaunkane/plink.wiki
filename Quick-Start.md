This page provides instructions for getting started with making your own game using plink.

## Creating a simple game

1. Download a copy of this repository
1. Copy the contents of the `template` directory to a new location
    - Alternately, you may want to copy one of the existing games from the `examples` directory
1. edit the file `gameLogic.js` to change how your game works
1. Upload your game to a web server

## Understanding the file structure

Games created with plink generally include the following files:

- `index.html` this page contains the HTML code for rendering the user interface
- `plink.css` style sheet file for your HTML
- `plink.js` the main library file
- `gameLogic.js` code for your specific game

In general, you can make your game entirely by editing the `gameLogic.js` file. You should only need to edit the other files if you want to change something about how the library works, or if you wish to change how the user interface appears in the web browser.

Once you have a sense of how this all works, you can see more details about what you can do in the [[Language Features]] section. You can also learn about [[Publishing]] games made with plink.