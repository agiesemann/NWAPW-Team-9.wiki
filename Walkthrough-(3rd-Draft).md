Open app. Splash screen loads before interface.

Main menu displays with Help button, Start button, Reset button, and Tune button.

When Help button is clicked, instructions are displayed on screen.

When start button is clicked, screen prompts for note and audio begins to record input from guitar for a preset amount of time (20 sec).

Audio input is saved in a byte array.

Audio is compared to different possible note frequencies using different sampling rates.

The audio is identified by matching or closely matching the nearest note frequency.

The identified played note name is displayed onscreen next to the note prompted.

The reset button clears the screen and saved input.

The start button can then be clicked again and a randomly selected note prompt is displayed and audio starts recording again.

When the tune button is clicked, the tuner displays feedback that corresponds with the first string on the guitar. The tune button name is changed to "Next String". When clicked, the feedback corresponds with the next string in line. After being clicked five times (the number of guitar strings), the tuner feedback stops. 