# Python Bot Plays the Chrome Dinosaur Game

A small Python bot that plays the Chrome offline Dinosaur game by itself. It watches the screen, spots obstacles in front of the dinosaur and presses the right key to jump or duck.

## How it works

![Python Bot Plays the Chrome Dinosaur Game architecture](docs/architecture.png)

The bot runs one loop, as fast as the machine allows:

1. **Capture** the screen with Pillow's `ImageGrab` and convert it to greyscale.
2. **Check two regions** of pixels just ahead of the dinosaur: an upper one where birds fly and a lower one where cacti stand.
3. **React** when a dark pixel appears in a region: press **down** to duck under a bird or **up** to jump over a cactus, using PyAutoGUI.

There is no machine learning here. It is a simple, fast example of screen reading and input automation.

## Running it

```bash
pip install pyautogui pillow
python "Python Bot Plays Dinosaur Game.py"
```

1. Open `chrome://dino` in Chrome and keep the window maximised.
2. Start the script, then switch to Chrome within two seconds and press space to start the game.
3. Stop the bot with `Ctrl+C` in the terminal.

The pixel regions are hard coded for the screen the bot was written on. On a different resolution or zoom level, adjust the ranges in `isCollide()`; the commented block at the bottom of the script draws the regions on a screenshot to help line them up.

## Tech stack

Python, PyAutoGUI, Pillow

## Author

**Devendra Chaudhari** · [Portfolio](https://devachaudhari.github.io/Devendra-Portfolio/) · [LinkedIn](https://www.linkedin.com/in/devendra-chaudhari-40a79321a/)
