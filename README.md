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
