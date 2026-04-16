# TypeScript Vehicle Checkpoint

A small TypeScript example demonstrating a `Vehicle` interface and a `Car` class implementation.

## Project Structure

- `vehicle.ts` - TypeScript source file defining the `Vehicle` interface and `Car` class.
- `vehicle.js` - Compiled JavaScript output generated from `vehicle.ts`.
- `package.json` - Project configuration and scripts.

## Features

- Defines a `Vehicle` interface with `make`, `model`, `year`, and `start()`.
- Implements a `Car` class that satisfies the `Vehicle` interface.
- Instantiates `Car` and calls `start()` to log a message.

## Requirements

- Node.js
- TypeScript

## Install

```bash
npm install
```

## Run

```bash
npm run dev
```

This command compiles `vehicle.ts` and runs the resulting `vehicle.js` file.

## Expected Output

```bash
Car engine started
```
