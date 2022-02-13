## What are the system requirements?

Plink should work in any modern browser that supports the [Web Audio API](https://caniuse.com/?search=webaudio) on desktop or mobile. Games made using plink support keyboard input or touch input on any devices that support them. 

## What can I build with plink?

Plink is designed to support creation of simple, shareable audio games. The [examples]() directory includes a list of games that I've made using the library. Some types of games that have been created include:

- Choose your own adventure / text games
- Action games
- Puzzle games
- Rhythm games 
- Trivia games

## What can't I build with plink?

By design, plink games are simple and lack many advanced features. Specifically, plink currently provides no support for:

- synthesizing new sounds;
- 3D audio (or even complex 2D audio, such as moving sound sources);
- custom text-to-speech voices;
- custom input schemes (such as text input).

In general, plink should work well for small and simple games but probably won't scale to any kind of complicated game. Of course, plink is open source and so you can change it and add features to suit your needs. Plink's audio features are built on top of the [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) and so you can extend Plink's audio capabilities using Web Audio. This document also lists some [alternative tools for making audio games.](https://github.com/shaunkane/plink/wiki/Frequently-Asked-Questions#i-dont-like-plink-what-else-can-i-use-to-make-accessible-games)

## Where can I get sound effects for my games?
You can acquire sound effects for your games from various sources:

- Downloading sounds from [freesound.org](https://freesound.org)
- Synthesizing sounds using apps such as [jfxr](http://jfxr.frozenfractal.com)
- Recording sounds from your own environment.

Additionally, plink provides the ability to automatically find and load sounds based on their description. See the [rhythm game demo](https://github.com/shaunkane/plink/tree/main/examples/rhythm) for examples.

## In what ways is plink accessible?

See the page on [[Accessibility]].

## What do I need to get started making my own games?

See the [[Quick Start]] page for instructions on setting up your first game.

Plink games are written in JavaScript. You should probably have some basic knowledge of JavaScript before trying to make your own game. Personally I have found [Mozilla Developer Network](https://developer.mozilla.org/en-US/) to be a very helpful reference. If you want to understand or change how the underlying code works, it would help to be familiar with JavaScript [classes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes), [events](https://developer.mozilla.org/en-US/docs/Web/Events/Creating_and_triggering_events), [arrow functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions), [asynchronous functions](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous/Async_await), and the [Document Object Model (DOM)](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Introduction). Since plink provides control of audio playback, you shouldn't need to know much about [web audio](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) unless you want to change the underlying source code.

While you can "run" a plink game by dragging the HTML file into a browser window, the browser's security functions typically prevent the game from loading audio, and so you should expect to place your games online using a web host. See [[Publishing]] for more information.

## Can I publish games made with plink?

Yes! 

Plink is published under the [Mozilla Public License version 2.0](https://www.mozilla.org/en-US/MPL/2.0/). This means that you can include this code in any games you make, including commercial games. However, you must include the licensing information with your product. If you make any changes to the plink library itself, you must publish those changes via the same open source license; this does not apply to the rest of your code. tl;drLegal provides a good [summary of the MPL v2 license in plain English.](https://tldrlegal.com/license/mozilla-public-license-2.0-(mpl-2))

See the [[Publishing]] page for more information about how to get your games online.

## Can I use plink in my educational activities?

Yes, that would be awesome! If you are planning to use plink as part of a course or workshop, I would love to hear about it. With the right documentation and starter projects, plink could be used in an introductory programming course or workshop.

## Why is it called plink?

A few years ago, along with my students, I developed another audio games library called [Bonk.](https://dl.acm.org/doi/pdf/10.1145/3202185.3202754?casa_token=yw50bKn9RrwAAAAA:_p80Tch1Cky-QGS5KQ0dg2d0sHFwcME3kyfcYcLtpQmhZGXIi8YmEQS6SzrLq72pg5OIS_2CQdM) Bonk included a number of features that have since made their way to plink, including:

- Simplified access to audio libraries for playing speech and sound effects;
- Automatically including sound effects based on a text search;
- Input methods that were standardized across games;
- (Relatively) easy sharing of games.

Plink was built from scratch and makes some different design decisions. The most notable change is that plink apps can be hosted anywhere rather than living on a centralized server. Both Bonk and Plink are onomatopoetic, while plink is smaller and more focused in scope.

## I don't like plink. What else can I use to make accessible games?

If plink isn't the right fit for your project, you certainly have other options. In some cases, you may be able to achieve your changes by editing plink's source code. If that doesn't work, plink largely leverages the [Web Audio API](https://caniuse.com/?search=webaudio), so you may be able to achieve your goals using that library directly.

In addition, here are some other tools that might be useful:

- [Quorum](https://quorumlanguage.com) is a programming language designed with accessibility in mind. Quorum provides tools for creating both video- and audio-based games.
- [syngen](https://github.com/nicross/syngen) is another JavaScript library for creating audio games. syngen provides more robust support for synthesizing and managing audio.
- [lucia](https://github.com/luciasoftware/lucia) is another audio game engine, written in Python.
- [Twine](https://twinery.org) is a user-friendly tool that primarily focuses on creating text-based games on the web. However, it is possible to make Twine games that are not accessible; see [Damon Wakes' article](https://damonwakes.wordpress.com/2019/11/14/make-your-twine-games-more-accessible/) for guidance.