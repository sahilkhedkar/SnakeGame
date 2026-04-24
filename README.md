# Snake Game

A modern browser-based Snake Game built with JavaScript and Vite.

This project includes:

- Smooth keyboard controls
- Theme and difficulty selection
- Sound toggle support
- Local best-score persistence
- Pause menu with Objective and Controls popups
- Game-over flow with Play Again

## Tech Stack

- HTML5 Canvas
- Vanilla JavaScript (ES Modules)
- CSS3
- Vite

## Project Structure

```text
src/
	index.html
	css/
		styles.css
	scripts/
		index.js
		difficulty.js
		themes.js
		sound.js
		utils.js
		classes/
			betterboard.js
			snake.js
			food.js
assets/
	audio/
	pictures/
```

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/sargam-poudel/SnakeGame.git
```

### 2. Go to the Project Folder

```bash
cd SnakeGame
```

### 3. Install Dependencies

Use either npm or yarn.

```bash
npm install
```

or

```bash
yarn
```

### 4. Start the Development Server

```bash
npm run start
```

or

```bash
yarn start
```

The app will run locally and print the URL in the terminal.

## Controls

- Move Up: Arrow Up or W
- Move Down: Arrow Down or S
- Move Left: Arrow Left or A
- Move Right: Arrow Right or D
- Pause/Menu: Escape

## Scripts

- Start dev server: `npm run start` or `yarn start`
- Preview production build: `npm run preview` or `yarn preview`

## Gameplay Rules

- Eat food to increase your score.
- Hitting walls ends the game.
- Colliding with yourself ends the game.

## Contributing

Please read CONTRIBUTING.md before opening a pull request.

## License

This project is licensed under the ISC License.
