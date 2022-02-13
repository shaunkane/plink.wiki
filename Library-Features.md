This page contains code snippets that show off plink's various features. These examples are not self contained; instead, the page links to example projects that include these features.

See [[Quick Start]] for an overview of the various files used in a plink game. For the examples on this page, it is expected that code would be written in the file `gameLogic.js`, although you can customize the file structure to match your specific project.

## Project template
Plink provides a standard project template that includes HTML, CSS, and JavaScript files. Copying the files in the [template folder](https://github.com/shaunkane/plink/tree/main/template) will allow you to get started quickly. You can change most of the game behaviors by editing the file `gameLogic.js` as shown in the examples. You may want to edit the HTML or CSS files to customize the visual presentation of the UI, but this is not necessary. You should only need to edit other source files if you want to change or extend the capabilities of the library.

## Main functions and classes
The file `gameLogic.js` contains a set of JavaScript functions that are called automatically by the library. These functions provide convenient places to load sounds and other resources, capture player input, run the game itself. See the [template files](https://github.com/shaunkane/plink/tree/main/template) for more details.

The library's capabilities can be accessed in your JavaScript code by accessing a set of global JavaScript objects (via `window.XXX`). The following objects contain the majority of the library's functionality.

- `window.AudioManager` - control speech and audio playback
- `window.UserInterface` - control the visual user interface

Most features are available via the AudioManager object. The rest of this document shows brief examples of the library's main features.

## Speech


## Loading and playing sound effects

### Loading sound effects from Freesound

### Combining speech and sound effects

### Background sound

## User input
Plink uses a **virtual controller model**: games are designed assuming that the player will interact using a set of buttons corresponding to a game controller: *Up, Down, Left, Right, A, B,* and *Start.* This allows plink games to be controlled by multiple types of devices, specifically keyboard input and touch screen gestures.

The built-in `handleInput` function is called when a controller button is used, however it is actuated. See any of the [included examples](https://github.com/shaunkane/plink/tree/main/examples) for a demonstration.

## Timed events
Many types of games may rely on time-sensitive inputs. One way to handle event timing is to use the library's built in timer, accessed via `window.AudioManager.getTime()` to determine when events should begin or event. The [rhythm](https://github.com/shaunkane/plink/tree/main/examples/rhythm) and [boxing](https://github.com/shaunkane/plink/tree/main/examples/boxing) examples show some ways to handle time-sensitive input.

## Adding a visual UI
While plink is primarily an audio game library, it is possible to add a visual user interface component by manipulating the HTML document object model, or an HTML Canvas tag, via JavaScript. The [Boxing example](https://github.com/shaunkane/plink/tree/main/examples/boxing) demonstrates the combination of audio and visual UI.