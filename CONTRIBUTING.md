# Contributing Guidelines

Thank you for considering contributing to this project! We welcome contributions of all kinds – bug reports, feature requests, documentation improvements, and code contributions. Please follow these guidelines to make the process smooth for both you and the maintainers.

## Getting Started

1. **Fork the repository**
   - Click the **Fork** button at the top right of the repository page.
2. **Clone your fork**
   ```bash
   git clone https://github.com/<your-username>/repo-name.git
   cd repo-name
   ```
3. **Create a new branch** for your work:
   ```bash
   git checkout -b <descriptive-branch-name>
   ```
   Use a clear, concise name that reflects the purpose of the change (e.g., `fix-typo-readme`, `add-logging`, `feature-auth`).

## How to Contribute

### Reporting Bugs
- Open an issue with the **Bug report** template.
- Include a clear description, steps to reproduce, expected vs. actual behavior, and any relevant logs or screenshots.

### Suggesting Enhancements
- Open an issue with the **Feature request** template.
- Provide a detailed description of the proposed change and its benefits.

### Submitting Code Changes
1. **Make your changes**
   - Follow the existing code style (use `flake8`/`eslint` if applicable).
   - Add or update tests as needed.
2. **Run the test suite** to ensure everything passes.
3. **Commit your changes** with a descriptive commit message.
   ```bash
   git add .
   git commit -m "Brief description of the change"
   ```
4. **Push to your fork**
   ```bash
   git push origin <descriptive-branch-name>
   ```
5. **Open a Pull Request**
   - Select the base branch `main` (or the appropriate target branch).
   - Provide a clear PR title and description.
   - Reference any related issues (e.g., `closes #12`).
   - Ensure the PR passes all CI checks.

## Code Style & Quality
- Follow the existing coding conventions (indentation, naming, etc.).
- Run linting tools before committing.
- Write unit tests for new functionality or bug fixes.
- Keep changes focused; avoid mixing unrelated changes in a single PR.

## Review Process
- Maintainers will review your PR and may request changes.
- Be responsive to feedback and make any required updates.
- Once approved, the PR will be merged.

## Thank You!
Your contributions help make this project better for everyone. Thank you for your time and effort!
