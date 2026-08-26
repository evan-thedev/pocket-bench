# Pocket Bench

A junior-portfolio original browser game that looks like a Game Boy / DMG handheld, with a tiny original game called **Spark Catch** on the LCD.

## 🎮 What It Is

Pocket Bench is a nostalgic browser-based game that recreates the classic Game Boy aesthetic using pure CSS and vanilla JavaScript. The handheld shell features a detailed plastic bezel, green-gray LCD display, D-pad, A/B buttons, START/SELECT controls, and authentic styling details like the "DOT MATRIX WITH STEREO SOUND" label and battery LED.

Inside this virtual handheld runs **Spark Catch**, an original mini-game where you control a probe to catch sparks on an 8x8 grid before they vanish.

## 🕹️ How to Play

### Game Objective
- Move your probe (dark square) around the grid
- Catch sparks (yellow flashing squares) by moving to their cell and pressing the A button
- Don't let sparks disappear! You lose a life when a spark vanishes
- Game over when you run out of lives (3 total)
- Rack up points and beat your high score!

### Controls

**Keyboard:**
- **D-pad Movement:** Arrow keys or WASD
- **A Button (catch):** Z or J
- **B Button:** X or K
- **START:** Enter (start/restart game)
- **SELECT:** Shift

**Touch/Mobile:**
- Tap the on-screen D-pad to move
- Tap the A button to catch sparks
- Tap START to begin or restart the game
- All buttons are large touch targets optimized for mobile play

## 🛠️ Tech Stack

- **HTML5** - Structure and content
- **CSS3** - Game Boy styling, animations, responsive layout
- **Vanilla JavaScript** - Game logic, no frameworks or libraries
- **No build step** - Just open `index.html` in a browser

## 🎨 Design

The handheld design is inspired by classic Game Boy aesthetics but built from scratch with original CSS. Features include:
- Plastic bezel with realistic shadows and gradients
- Authentic LCD green palette (#9bbc0f)
- Physical button styling with press animations
- Responsive design that works on desktop and mobile
- Touch-friendly controls for mobile gameplay

## 📦 Development

```bash
# Clone the repository
git clone https://github.com/evan-thedev/pocket-bench.git

# Open in browser
open index.html
```

No dependencies, no build process, no installation required. Just open the HTML file!

## 🌐 Live Demo

After merge, this game will be available at:  
**https://evan-thedev.github.io/pocket-bench/**

## 📄 License

MIT License - See [LICENSE](LICENSE) file for details

## 👤 Author

**Evan Parrott**

For questions or feedback: coppercoffin@gmail.com

---

*Made with CSS and vanilla JavaScript as a junior portfolio piece to demonstrate game development, CSS styling, and touch/keyboard input handling.*
