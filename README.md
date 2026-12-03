# Quiz CLI

An interactive command-line quiz game for learning JavaScript and programming fundamentals. The application loads category-based questions from a local JSON file, presents multiple-choice prompts, and reports results with answer review.

## Features

- Three quiz categories: JavaScript Basics, Node.js Fundamentals, and General Programming.
- Choice of all available questions, or three/five-question sessions when a category contains enough questions.
- Randomized question order using the Fisher–Yates shuffle algorithm.
- Numbered multiple-choice input with validation.
- Per-question correctness feedback and optional explanations.
- Visual progress bar, final score, performance message, and incorrect-answer review.
- ANSI terminal styling implemented with Node.js code only; no external runtime dependencies.

## Prerequisites

- [Node.js](https://nodejs.org/) **18.0.0 or later**.
- A terminal capable of interactive standard input/output. ANSI escape-code support is recommended for colored output.

## Setup

Clone the repository, enter its directory, and install the project metadata:

```bash
git clone <repository-url>
cd quiz-cli
npm install
```

> The manifest declares no external dependencies. `npm install` is still a conventional setup step and can create the lockfile used by your environment.

## Run the Quiz

Start the interactive application with the package script:

```bash
npm start
```

This runs:

```bash
node index.js
```

At runtime, select a category, choose the number of questions, enter the number corresponding to each answer, and respond to the replay prompt with `y` or `n`.

## Tests

The package manifest exposes the following test command:

```bash
npm test
```

It executes Node.js's built-in test runner:

```bash
node --test
```

No test files are present in the current repository structure.

## Quiz Content

Questions are stored in `data/questions.json`. Each category contains a display name and five questions. Every question provides:

- `question` — the prompt shown to the player.
- `options` — an array of answer choices.
- `answer` — the zero-based index of the correct option.
- `explanation` — text displayed after the answer is evaluated.

Current categories:

| Category ID | Display name | Questions |
| --- | --- | ---: |
| `javascript` | JavaScript Basics | 5 |
| `nodejs` | Node.js Fundamentals | 5 |
| `general` | General Programming | 5 |

## Project Structure

```text
quiz-cli/
├── data/
│   └── questions.json     # Quiz categories, questions, answers, and explanations
├── src/
│   ├── colors.js          # ANSI color and formatting helpers
│   ├── input.js           # Readline prompts, selection, confirmation, and pause helpers
│   └── quiz.js            # Quiz state, question flow, scoring, and result rendering
├── index.js               # CLI entry point and application loop
├── package.json           # Package metadata, scripts, module mode, and Node.js requirement
└── README.md              # Project documentation
```

## Implementation Details

- The project uses native ECMAScript modules, configured by `"type": "module"` in `package.json`.
- `index.js` reads `data/questions.json` with `node:fs/promises`, resolving its path from `import.meta.url`.
- User interaction is implemented with Node.js's built-in `node:readline` module.
- Questions are shuffled before each quiz; the selected subset is taken from the chosen category before being passed to the quiz.
- Results include the score, percentage, a percentage-based performance message, and a review of incorrect answers.

## Package Metadata

| Field | Value |
| --- | --- |
| Name | `quiz-cli` |
| Version | `1.0.0` |
| License | MIT |
| Module entry point | `index.js` |
| Node.js engine | `>=18.0.0` |
| External dependencies | None declared |

## Configuration and Environment

The repository contains no environment-variable configuration, `.env` example file, Dockerfile, or external service configuration. Quiz data is read locally from `data/questions.json`.

## Available Scripts

| Command | Underlying command | Purpose |
| --- | --- | --- |
| `npm start` | `node index.js` | Launch the interactive quiz. |
| `npm test` | `node --test` | Run tests discovered by Node.js's built-in test runner. |
