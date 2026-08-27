# 🐱 Mood-Based Cat Meme Generator

A fun and interactive JavaScript project that generates **cat memes and GIFs based on the user's mood**.

The user selects an emotion, optionally chooses to see only GIFs, and the application finds a matching cat image/GIF and displays it in a modal.

This project helped me practice **JavaScript fundamentals, DOM manipulation, event handling, arrays, and ES6 modules** while building something interactive and fun.

---

## ✨ Features

- 😄 Select a mood/emotion
- 🐱 Get a cat image matching the selected mood
- 🎬 Option to display only GIFs
- 🎲 Randomly selects a cat when multiple matches are available
- 🖼️ Displays the selected cat inside a modal
- ❌ Close the meme modal
- 🎨 Highlights the currently selected mood

---

## 📚 What I Learned

### 1. `for...of` Loop

Used the `for...of` loop to iterate directly over elements in a collection.

```javascript
for (let radio of radios) {
    radio.classList.remove('highlight')
}
