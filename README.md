# Quiz CLI

An interactive command-line quiz game for learning programming concepts. Choose a category, answer a selected number of multiple-choice questions, receive immediate feedback and explanations, then review your results.

## Contents

- [Features](#features)
- [Prerequisites](#prerequisites)
- [Setup](#setup)
- [Run the Quiz](#run-the-quiz)
- [How It Works](#how-it-works)
- [Question Data](#question-data)
- [Project Structure](#project-structure)
- [Scripts](#scripts)
- [Dependencies](#dependencies)
- [Implementation Notes](#implementation-notes)
- [License](#license)

## Features

- Interactive terminal prompts powered by Node.js `readline`.
- Three quiz categories: JavaScript Basics, Node.js Fundamentals, and General Programming.
- Choose all available questions, or three/five questions when the selected category has enough questions.
- Randomized question order using the Fisher–Yates shuffle algorithm.
- Multiple-choice answer validation with immediate correct/incorrect feedback.
- Explanations for questions and a review of incorrect answers.
- Progress bar, final score, percentage, and performance message.
- ANSI-colored terminal output without third-party packages.

## Prerequisites

- [Node.js](https://nodejs.org/) **18.0.0 or later**.
- A terminal capable of interactive standard input/output.

## Setup

1. Clone the repository and enter its directory:

   ```bash
   git clone <repository-url>
   cd <repository-directory>
   ```

2. Install the project dependencies:

   ```bash
   npm install
   ```

   The project does not declare external runtime dependencies; this command prepares the project using its `package.json` manifest.

## Run the Quiz

Start the interactive application with:

```bash
npm start
```

This runs:

```bash
node index.js
```

At runtime, select a category and question count by entering the displayed option number. For each question, enter the number corresponding to your answer. After the result screen, answer `y` to play another quiz or `n` to exit.

## How It Works

1. The application loads `data/questions.json` when it starts.
2. It displays the available categories in the order defined by that JSON file.
3. It offers **All questions**, plus **3 questions** and **5 questions** only when the category contains at least that many questions.
4. The selected questions are shuffled before the quiz begins.
5. Each answer is recorded and compared with the zero-based `answer` index in the question data.
6. The final screen shows the category, score, percentage, a performance message, and any incorrect answers with their correct choices.

Input validation is applied to numbered selections: the application continues prompting until a valid option number is entered. The replay prompt treats an answer beginning with `y` (case-insensitive) as confirmation.

## Question Data

Questions are stored in `data/questions.json`. The current data defines three categories, each containing five questions:

| Category key | Display name | Topics |
| --- | --- | --- |
| `javascript` | JavaScript Basics | Constants, arrays, strict equality, data types, and `typeof null` |
| `nodejs` | Node.js Fundamentals | File system module, event loop, project initialization, command-line arguments, and ES6 imports |
| `general` | General Programming | APIs, recursion, JSON, callbacks, and version control |

Each question follows this structure:

```json
{
  "question": "Question text",
  "options": ["First option", "Second option"],
  "answer": 0,
  "explanation": "Explanation shown after an answer is submitted."
}
```

`answer` is the zero-based index of the correct item in `options`.

## Project Structure

```text
.
├── data/
│   └── questions.json     # Quiz categories, questions, choices, and explanations
├── src/
│   ├── colors.js          # ANSI color and style helpers
│   ├── input.js           # Readline interface and interactive prompt helpers
│   └── quiz.js            # Quiz state, question flow, scoring, and results
├── index.js               # Application entry point and main game loop
└── package.json           # Package metadata, Node.js requirement, and npm scripts
```

## Scripts

The `package.json` file defines the following npm scripts:

| Command | Underlying command | Purpose |
| --- | --- | --- |
| `npm start` | `node index.js` | Starts the interactive quiz. |
| `npm test` | `node --test` | Runs tests discovered by Node.js's built-in test runner. |

## Dependencies

This project has no declared third-party dependencies. It uses Node.js built-in modules:

- `node:fs/promises` to read the question JSON file.
- `node:path` and `node:url` to resolve the question file relative to the ES module entry point.
- `node:readline` to collect terminal input.

The package is configured as an ES module project with:

```json
{
  "type": "module",
  "engines": {
    "node": ">=18.0.0"
  }
}
```

## Implementation Notes

- `index.js` clears the terminal and renders a welcome banner before category selection.
- `src/quiz.js` maintains quiz progress, score, and answer history in the `Quiz` class.
- Question order is randomized per quiz; answer choices remain in their order from `questions.json`.
- `src/colors.js` applies ANSI escape codes directly, so no color library is required.
- Errors encountered while loading or running the quiz are printed with a message and stack trace, and the process exits with status code `1`.

## License

This project is licensed under the [MIT License](https://opensource.org/license/mit), as declared in `package.json`.
