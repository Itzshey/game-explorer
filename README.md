# Game Explorer 🎮

An interactive website that lets you search for your favorite video games and learn more about them.


---

## Technologies used 💻

- Figma (UI prototyping)
- HTML5
- CSS3
- JavaScript
- Node.js
- Express.js
- REST APIs

---

## Features ✨

- **Home page** showing the most popular games on the RAWG platform.
- **Game cards** with each game's name, platforms and genres.
- **Search bar** to look up games by title and find the most relevant results.
- **Details page** that opens when you click a card, with an in-depth view of the game: description, publisher, release date and more.

---

## Screenshots 📷

<img width="600" height="320" alt="Home page with popular games" src="https://github.com/user-attachments/assets/dd9d583a-a4fb-45c6-9faa-25546d4562e6" />
<img width="400" height="320" alt="Game details page" src="https://github.com/user-attachments/assets/dbaa4d0a-e448-4f6e-b01c-e49c391e4095" />

---

## Design 🎨

The UI was prototyped in Figma before development: [Game Explorer on Figma](https://www.figma.com/site/tnDkyeaYYC2mLrvUHQrchd/Game-Explorer?t=l2lF0cqGHlHQMwa1-1).

---

## What I learned 📖

This was my first project consuming an external API. It taught me how HTTP requests work and gave me a deeper understanding of how the frontend and backend communicate. I also learned a lot more about CSS and how to make pages interactive.

---

## Project status 🔄

✅ Working. Planned improvements:

- Fix UI bugs in the card hover animation
- Show a friendly message when the API doesn't respond

---

## How to run locally 🛠️

### Prerequisites

- [Node.js](https://nodejs.org/) 18 or newer (npm is included)
- A free API key from [RAWG](https://rawg.io/apidocs)

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Itzshey/game-explorer.git
   ```

2. Navigate to the project folder:

   ```bash
   cd game-explorer
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Configure your API key: copy `.env.example` to a new file named `.env` and add your key:

   ```
   API_KEY=your_key_here
   ```

   > 🔒 Never share or commit your API key. The `.env` file is listed in `.gitignore`.

### Running the project

Start the server:

```bash
npm start
```

Then open [http://localhost:3000/home.html](http://localhost:3000/home.html) in your browser.

You're all set. Enjoy exploring games! 🎮

---

## Credits

Game data provided by [RAWG](https://rawg.io).
