# 🗝️ Treasure Unlock Puzzle Game

A browser-based puzzle and trivia game built with JavaScript, **p5.js**, and **p5.sound**. Crack three scrambled coding clues inside the cave to reach a score of 3 and unlock the treasure!

🔗 **[Play the Live Demo](https://anushreya-satish.github.io/Treasure-Hunt/)**

## 🎮 How to Play
* **Read the Clues & Hints:** Look at the scrambled letters and hints (`clues()`) for each challenge.
* **Enter & Check Codes:** Type your answer into each input box and click **Check** (`Security`).
* **Unlock the Treasure:** Solve all 3 clues (`score === 3`) to switch to the treasure background and reveal the **!!TREASURE UNLOCKED!!** message.

## 💡 What I Practiced
* Building interactive DOM controls in p5.js (`createInput`, `createButton`, `.value()`, and `.hide()`).
* Structuring game logic across classes and helper functions (`Security`, `System`, and `clues()`), including case-insensitive code checking (`toUpperCase()`).
* Preloading images and background music (`loadImage`, `loadSound`, `music.play()`) and switching scenes based on `score`.
