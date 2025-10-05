# 🎮 Simon Game

A browser-based implementation of the classic **Simon** memory game built with HTML, CSS, and JavaScript. Test your memory by repeating increasingly complex color sequences!

## 📋 Table of Contents
- [About the Game](#about-the-game)
- [Features](#features)
- [How to Play](#how-to-play)
- [Technologies Used](#technologies-used)
- [File Structure](#file-structure)
- [Installation](#installation)
- [Game Logic](#game-logic)
- [Customization](#customization)
- [Screenshots](#screenshots)

## 🎯 About the Game

Simon is a classic memory skill game where players must repeat a sequence of colors shown by the computer. Each round adds one more color to the sequence, making it progressively harder. One wrong move and it's game over!

This implementation features:
- Retro gaming aesthetics with the "Press Start 2P" font
- Visual and audio feedback for each button press
- Progressive difficulty with unlimited levels
- Instant game over detection with restart capability

## ✨ Features

- **Progressive Difficulty**: Each level adds one more color to the sequence
- **Audio Feedback**: Unique sound for each color button, plus a special "wrong" sound for game over
- **Visual Effects**: 
  - Button flash animations when the computer shows the sequence
  - Press effects when user clicks buttons
  - Red screen flash on game over
- **Responsive Design**: Centered layout with a clean, retro gaming interface
- **Real-time Validation**: Checks each user input immediately, not just at the end
- **Level Tracking**: Displays current level in the header

## 🎮 How to Play

1. **Start**: Press any key on your keyboard to begin
2. **Watch**: The computer will flash a colored button and play its sound
3. **Repeat**: Click the same button that the computer showed
4. **Continue**: If correct, the computer adds one more color to the sequence
5. **Remember**: Repeat the entire sequence in the correct order
6. **Challenge**: Keep going as long as you can remember the pattern!
7. **Game Over**: Make a mistake and the game ends - press any key to restart

### Rules
- You must click the buttons in the exact order shown
- The sequence grows by one color each level
- There's a 1-second delay before the next sequence starts
- Any wrong click immediately ends the game

## 🛠️ Technologies Used

- **HTML5**: Structure and layout
- **CSS3**: Styling and animations
- **JavaScript (ES6)**: Game logic and interactivity
- **jQuery 3.7.1**: DOM manipulation and event handling
- **Google Fonts**: "Press Start 2P" retro gaming font

## 📁 File Structure

```
Simon Game Challenge Starting Files/
│
├── One.html           # Main HTML file (game interface)
├── styles.css         # CSS styling and animations
├── game.js            # Game logic and event handlers
├── README.md          # Project documentation
│
└── sounds/            # Audio files directory
    ├── blue.mp3       # Blue button sound
    ├── green.mp3      # Green button sound
    ├── red.mp3        # Red button sound
    ├── yellow.mp3     # Yellow button sound
    └── wrong.mp3      # Game over sound
```

## 🚀 Installation

1. **Clone or Download** this repository to your local machine

2. **Navigate** to the project directory:
   ```bash
   cd "Simon Game Challenge Starting Files"
   ```

3. **Open** `One.html` in your web browser:
   - Double-click the file, or
   - Right-click → Open with → Your preferred browser, or
   - Use a local server (optional)

4. **Play!** Press any key to start the game

> **Note**: No build process or dependencies required. Just open and play!

## 🧠 Game Logic

### Game Flow

1. **Initialization**
   - Game starts in waiting mode (`gameStart = true`)
   - Level is set to 0
   - Arrays are empty

2. **Start Game** (on keypress)
   - `gameStart` flag set to false
   - `nextSequence()` is called

3. **Next Sequence**
   - Random color is selected
   - Level increments
   - Color is added to `gamePattern` array
   - Button flashes and sound plays

4. **User Input**
   - User clicks colored buttons
   - Each click is added to `userClickedPattern` array
   - Button shows "pressed" effect
   - Sound plays

5. **Validation** (after each click)
   - Compares user's click with corresponding position in game pattern
   - **If wrong**: Game over sequence, reset to start
   - **If correct**: 
     - If sequence is complete: Wait 1 second, then show next sequence
     - If sequence is incomplete: Wait for next click

6. **Game Over**
   - "Wrong" sound plays
   - Screen flashes red
   - Title shows restart message
   - All variables reset
   - Ready to start again with any keypress

### Key Variables

| Variable | Type | Purpose |
|----------|------|---------|
| `buttonColours` | Array | Stores available colors ["red", "blue", "green", "yellow"] |
| `gamePattern` | Array | Computer's sequence of colors |
| `userClickedPattern` | Array | User's clicked sequence |
| `gameStart` | Boolean | Tracks if game has started (prevents double-start) |
| `level` | Number | Current level/round number |

### Key Functions

| Function | Purpose |
|----------|---------|
| `nextSequence()` | Generates next color, updates level, adds to pattern |
| `playSound(name)` | Plays audio file for given color/event |
| `startOver()` | Resets game state and shows game over feedback |
| Button click handler | Processes user input and validates against pattern |
| Keydown handler | Starts the game on first keypress |

## 🎨 Customization

### Change Colors
Edit the button colors in `styles.css`:
```css
.red { background-color: red; }
.green { background-color: green; }
.blue { background-color: blue; }
.yellow { background-color: yellow; }
```

### Adjust Difficulty
Modify timing in `game.js`:
```javascript
// Change delay before next sequence (default: 1000ms)
setTimeout(() => { nextSequence(); }, 1000);

// Change animation speed (default: 100ms)
$(`#${randomColor}`).fadeOut(100).fadeIn(100);
```

### Add More Colors
1. Add new color to HTML button grid
2. Add color name to `buttonColours` array in `game.js`
3. Create corresponding CSS class
4. Add sound file to `sounds/` directory

### Customize Sounds
Replace the `.mp3` files in the `sounds/` directory with your own audio files (keep the same filenames).

## 📸 Screenshots

### Game Start
Initial screen prompting user to press a key.

### In Progress
Game showing current level with colored buttons.

### Game Over
Red flash effect when the player makes a mistake.

## 🎓 Learning Outcomes

This project demonstrates:
- Event handling (keyboard and mouse events)
- DOM manipulation with jQuery
- Array operations and comparisons
- Animation and timing functions
- Audio playback in web browsers
- Game state management
- Conditional logic and flow control

## 📝 License

This project is open source and available for educational purposes.

## 🤝 Contributing

Feel free to fork this project and add your own enhancements! Some ideas:
- Add difficulty levels (speed variations)
- Implement a high score system with local storage
- Add more buttons/colors for advanced mode
- Create mobile-responsive touch controls
- Add sound on/off toggle

## 🎉 Have Fun!

Enjoy testing your memory skills! How many levels can you complete?

---

**Made with ❤️ for learning and fun!**
