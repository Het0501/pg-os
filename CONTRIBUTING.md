# Contributing to PG OS

Thank you for your interest in contributing to PG OS!

PG OS is an open-source property and PG operations management project. Contributions, suggestions, bug reports, and improvements are welcome.

## Getting Started

1. Fork this repository.
2. Clone your fork.
3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open `http://localhost:3000`.

## How to Contribute

### Reporting Bugs

- Check existing issues before creating a new one.
- Explain the problem clearly.
- Include steps to reproduce it.
- Mention expected and actual behaviour.
- Add screenshots when relevant.

### Suggesting Features

- Explain the problem the feature solves.
- Describe the proposed functionality.
- Include relevant use cases.

### Submitting Code

1. Create a branch from the latest `main` branch.
2. Use descriptive branch names.

   Examples:
   - `feature/tenant-improvements`
   - `fix/vacancy-status`
   - `ui/property-dashboard`

3. Make focused changes.
4. Run validation:

   ```bash
   npx tsc --noEmit
   npm run build
   ```

5. Commit using clear messages.

   Examples:
   - `feat: improve tenant management`
   - `fix: correct vacancy status`
   - `ui: improve property dashboard`

6. Push your branch and open a Pull Request.

## Pull Request Guidelines

- Keep pull requests focused.
- Explain what changed and why.
- Link related issues.
- Include screenshots for
