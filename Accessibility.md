Plink is designed to help you make games that are accessible to a wide range of users. However, there are some places where there are unresolved accessibility issues.

## Accessibility features

- **Audio output:** plink games use audio as their primary interface and can include narration, sound effects, and background music.
- **Visual user interface:** plink provides a default visual user interface that writes out words and sound effects on screen as they are played. This includes stereo information for sound effects, indicating whether they are played on the left speaker, right speaker, or both.
- **Flexible input:** plink supports both keyboard and touch input for all games. By using a standardized input set (Up,Down,Left,Right,B,A,Start), any game that can be controlled using the keyboard can be fully controlled using gestures, and vice versa. Users can play games using a combination of keyboard and touch, as long as their device supports it.

## Limitations

- plink is self-voiced and could potentially cause inteference between a user's screen reader and the game's input or output mechanisms. This problem is not fully solved yet; see notes at [[How to Play]].
- Some games may require the user to identify the stereo panning of a sound—in other words, whether it is played on the left side, right side, or in the center. This may be difficult for some users or when using some devices. The approximate location of the sound is shown in the visual user interface.
- plink's visual UI displays all text that is read out and sound effects. However, there is currently no way to customize the size of the text or its duration on screen.
- Currently, there is no way to customize the keyboard bindings or other controls other than by editing the source code.
- plink games often rely on time-sensitive inputs, for example requiring the user to press the A button in sync with a beat. This timing is not user adjustable, and even worse, the timing may be off due to timing limitations of the browser.
- Currently, plink games do not support [gamepad input.](https://developer.mozilla.org/en-US/docs/Web/API/Gamepad_API/Using_the_Gamepad_API)