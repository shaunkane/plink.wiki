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
Plink uses the browser's built-in text-to-speech engine. To speak out some text, use `window.AudioManager.speak`. For example, you can use the following code to issue a greeing:
```
window.AudioManager.speak("Hello world");
```
Additionally, you can specify a preferred voice, or include a callback function that executes when the speech is completed. The [rhythm game](https://github.com/shaunkane/plink/tree/main/examples/rhythm) demonstrates these features.

## Loading and playing sound effects
Plink provides a simplified method for playing sound effects. First, you must load a sound file before your game begins. This is typically done in the `gameSetup` function. For example, to load a sound file named `thunder.wav`, you would enter:
```
async function gameSetup() {
  await window.AudioManager.addSound("thunder", "thunder.wav");
}
```
Later, you can play the sound as follows:
```
window.AudioManager.play("thunder");
```
It is also possible to specify the volume and panning of the sound. For example, to play the thunder sound at half volume and on the right speaker only, you would enter:
```
window.AudioManager.play("thunder", {volume: 0.5, panValue: 1);
```

### Loading sound effects from Freesound
Typically, a game designer will need to find, download, or create sounds for their games. See [[Frequently Asked Questions]] for suggestions about finding sound effects.

However, plink includes a feature that automatically finds and loads sound effects based on their text description. When using this feature, plink searches [freesound.org](https://freesound.org) for your chosen search terms and automatically chooses a brief sound that matches the description. This allows you to quickly prototype games in code only, without having to first hunt down sound files.

For example, to include a cow's "moo" sound in your game, you can simply type:
```
async function gameSetup() {
  await window.AudioManager.addFreesound("moo", YOUR_FREESOUND_KEY);
}
```
To use this feature, you must first set up a [Freesound API key](https://freesound.org/help/developers/).

Note that this feature automatically chooses a sound based on the sound name, and that sound may not necessarily be a good fit for your game. This feature is mostly useful for early prototyping, so that you can get started coding and find the right sounds later.

### Combining speech and sound effects
Plink provides support for interleaving speech and sound effects without having to worry about managing a queue of sounds. For example, after loading the `thunder` sound, you can type:
```
window.AudioManager.speakWithSoundEffects("It was a dark and stormy night {{thunder}} Seriously, it was very scary.");
```

Running this code will cause plink to read the first sentence ("It was a dark and stormy night"), then play the thunder sound effect, then read the second sentence.

### Background sound
Background sound can be played by first loading a sound, then playing it with the `loop: true` parameter included. For example, if you previously loaded a sound called "rain", you could loop it by typing

```
window.AudioManager.play("rain", {loop: true});
```
Later, you can cancel the loop with a call to `stopLoop`:
```
window.AudioManager.stopLoop("rain");

```

## User input
Plink uses a **virtual controller model**: games are designed assuming that the player will interact using a set of buttons corresponding to a game controller: *Up, Down, Left, Right, A, B,* and *Start.* This allows plink games to be controlled by multiple types of devices, specifically keyboard input and touch screen gestures.

The built-in `handleInput` function is called when a controller button is used, however it is actuated. See any of the [included examples](https://github.com/shaunkane/plink/tree/main/examples) for a demonstration.

## Timed events
Many types of games may rely on time-sensitive inputs. One way to handle event timing is to use the library's built in timer, accessed via `window.AudioManager.getTime()` to determine when events should begin or event. The [rhythm](https://github.com/shaunkane/plink/tree/main/examples/rhythm) and [boxing](https://github.com/shaunkane/plink/tree/main/examples/boxing) examples show some ways to handle time-sensitive input.

## Adding a visual UI
While plink is primarily an audio game library, it is possible to add a visual user interface component by manipulating the HTML document object model, or an HTML Canvas tag, via JavaScript. The [Boxing example](https://github.com/shaunkane/plink/tree/main/examples/boxing) demonstrates the combination of audio and visual UI.