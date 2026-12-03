# Quiz CLI

An interactive command-line quiz game for learning JavaScript, Node.js, and general programming concepts. The application loads locally stored question data, guides players through category and question-count selections, and displays scored results with review material for incorrect answers.

## Features

- Three built-in quiz categories:
  - JavaScript Basics
  - Node.js Fundamentals
  - General Programming
- Choose all available questions, or a three- or five-question quiz when the selected category supports it.
- Randomized question order using the Fisher–Yates shuffle algorithm.
- Numbered, validated terminal selections.
- Immediate correctness feedback and optional question explanations.
- Progress bar, final score percentage, performance message, and incorrect-answer review.
- ANSI-colored terminal output implemented without external dependencies.
- ES module-based Node.js implementation using built-in `fs`, `path`, `url`, and `readline` modules.

## Requirements

- [Node.js](https://nodejs.org/) **18.0.0 or later**
- A terminal capable of interactive standard input/output

## Setup

Clone the repository and install the project metadata:

```bash
git clone <repository-url>
cd quiz-cli
npm install
```

The repository declares no external runtime dependencies. `npm install` is still useful for standard npm project setup.

## Run the Quiz

Start the interactive application with:

```bash
npm start
```

This runs:

```bash
node index.js
```

Follow the terminal prompts to:

1. Choose a quiz category.
2. Select the number of questions.
3. Enter the number matching each answer.
4. Review the final score and any incorrect answers.
5. Choose whether to play another quiz.

## Scripts

| Command | Description |
| --- | --- |
| `npm start` | Runs the CLI with `node index.js`. |
| `npm test` | Runs Node.js’s built-in test runner with `node --test`. |

## Question Data

Questions are loaded at runtime from `data/questions.json`. Each category contains a display name and an array of questions. Questions use this structure:

```json
{
  "question": "Question text",
  "options": ["Option 1", "Option 2", "Option 3", "Option 4"],
  "answer": 0,
  "explanation": "Optional explanation shown after the answer."
}
```

`answer` is a zero-based index into `options`. The current data file provides five questions in each of its three categories.

## Project Structure

```text
quiz-cli/
├── data/
│   └── questions.json    # Categories and multiple-choice question data
├── src/
│   ├── colors.js         # ANSI styling helpers for terminal output
│   ├── input.js          # Readline prompts, selections, and confirmation helpers
│   └── quiz.js           # Quiz state, question flow, scoring, and results
├── index.js               # CLI entry point and application loop
└── package.json           # Project metadata, Node.js requirement, and npm scripts
```

## Implementation Notes

- `index.js` resolves its own directory from `import.meta.url`, then reads and parses `data/questions.json` using `node:fs/promises`.
- The project uses ES modules, configured by `"type": "module"` in `package.json`.
- `src/input.js` uses Node.js `readline` to provide Promise-based prompts and validates menu selections until a valid option number is supplied.
- `src/quiz.js` tracks the current question, score, answer history, completion state, and quiz progress. It shows explanations when a question provides one.
- `src/colors.js` wraps text in ANSI escape codes for colored and styled terminal output.

## Configuration and Environment

No environment variables, external services, or additional configuration files are required. Quiz content is configured directly in `data/questions.json`.

## License

This project is licensed under the [MIT License](https://opensource.org/licenses/MIT), as declared in `package.json`.
