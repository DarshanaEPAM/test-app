# quiz-cli

An interactive command-line quiz game for learning JavaScript and related programming concepts. The application presents multiple-choice questions by category, provides immediate feedback and explanations, and summarizes results at the end of each quiz.

## Features

- Interactive `readline`-based command-line interface
- Category selection:
  - JavaScript Basics
  - Node.js Fundamentals
  - General Programming
- Quiz-length selection:
  - All available questions
  - 3 questions, when available
  - 5 questions, when available
- Randomized question order using Fisher–Yates shuffling
- Four-option multiple-choice questions
- Input validation for numbered selections
- Immediate correct/incorrect feedback with explanations
- 30-character visual progress bar
- Final score and performance summary
- Review of incorrectly answered questions
- Replay support after completing a quiz
- Dependency-free ANSI terminal styling

## Prerequisites

- [Node.js](https://nodejs.org/) **18.0.0 or later**
- npm (included with Node.js)

The project uses native ES modules and Node.js built-in APIs. It has no runtime or development dependencies.

## Installation

Clone the repository and install the package metadata:

```bash
git clone https://github.com/DarshanaEPAM/test-app.git
cd test-app
npm install
```

> `npm install` does not install any external packages because the project has no dependencies or devDependencies.

## Usage

Start the quiz:

```bash
npm start
```

This runs:

```bash
node index.js
```

Follow the prompts to:

1. Choose a quiz category.
2. Choose the number of questions to answer.
3. Enter the number corresponding to each answer.
4. Review immediate feedback and explanations.
5. View the final score and any incorrect responses.
6. Choose whether to play another quiz.

## Gameplay Flow

At startup, the application loads bundled questions from `data/questions.json`.

For each quiz session:

1. Select a category.
2. Select **all**, **3**, or **5** questions where the category contains enough questions.
3. Questions are copied and shuffled before the quiz begins.
4. Answer each four-option question using a numbered selection.
5. Receive feedback:
   - Correct answers are acknowledged.
   - Incorrect answers display the correct answer and an explanation.
6. View a final summary with score and performance details.
7. Review incorrectly answered questions.
8. Confirm whether to replay or exit.

The application handles errors and closes the readline interface when the session ends.

## Question Categories

The bundled quiz data contains **15 total questions**, divided evenly across three categories:

| Category | Questions | Example Topics |
| --- | ---: | --- |
| JavaScript Basics | 5 | Constants, arrays, strict equality, primitive types, `typeof null` |
| Node.js Fundamentals | 5 | `fs`, event loop, `npm init`, `process.argv`, ES modules |
| General Programming | 5 | APIs, recursion, JSON, callbacks, version control |

## Question Data

Questions are stored in `data/questions.json`. Each question includes a prompt, four answer options, the zero-based index of the correct option, and an explanation.

Example schema:

```json
{
  "question": "Question text",
  "options": [
    "First option",
    "Second option",
    "Third option",
    "Fourth option"
  ],
  "answer": 0,
  "explanation": "Explanation of the correct answer."
}
```

- `question`: The text shown to the player.
- `options`: An array of four possible answers.
- `answer`: The zero-based index of the correct option.
- `explanation`: Additional context displayed with answer feedback.

## Project Structure

```text
test-app/
├── data/
│   └── questions.json       # Bundled quiz questions and answer metadata
├── src/
│   ├── colors.js            # ANSI styling and semantic terminal output helpers
│   ├── input.js             # Readline prompts, selections, confirmations, and input validation
│   └── quiz.js              # Quiz state, shuffling, progress, scoring, and review logic
├── index.js                 # CLI entry point and quiz-session orchestration
└── package.json             # Package metadata, Node.js requirement, and npm scripts
```

## Key Modules

### `index.js`

The application entry point:

- Reads quiz data from `data/questions.json` using Node.js built-ins.
- Creates and manages the readline-driven CLI session.
- Coordinates category and question-count selection.
- Starts quizzes and handles replay behavior.
- Handles errors and ensures the readline interface is closed.

### `src/input.js`

Reusable command-line input helpers:

- `createInterface`
- `prompt`
- `select`
- `confirm`
- `pressEnter`

The `select` helper validates numbered choices and returns an object in the following form:

```js
{
  index: 0,
  value: "Selected value"
}
```

`confirm` treats responses beginning with `y` as affirmative.

### `src/quiz.js`

Exports the `Quiz` class, which:

- Copies and Fisher–Yates shuffles question lists.
- Tracks question progress, answers, and score.
- Renders a 30-character progress bar.
- Displays correct and incorrect feedback.
- Shows answer explanations.
- Produces a final performance summary.
- Reviews incorrectly answered questions.

### `src/colors.js`

Provides dependency-free ANSI terminal formatting helpers, including semantic output helpers for:

- Success
- Error
- Warning
- Information
- Highlighted text

## Scripts

| Command | Description |
| --- | --- |
| `npm start` | Starts the interactive quiz CLI with `node index.js`. |
| `npm test` | Runs Node.js's built-in test runner with `node --test`. |

Run the test command with:

```bash
npm test
```

No test files are currently present in the repository, so the test command does not execute a project test suite at this time.

## Configuration

The project does not require environment variables, external services, or additional configuration files.

Quiz content is bundled locally in:

```text
data/questions.json
```

## License

This project is licensed under the [MIT License](https://opensource.org/licenses/MIT).