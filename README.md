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
