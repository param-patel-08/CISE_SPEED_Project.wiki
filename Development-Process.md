# Development Process

## Branching Standards
- **Feature Branches**: Create a new branch for each feature using the following naming convention:
  - `feature/short-description` for new features.
  - `bugfix/short-description` for bug fixes.
  - Example: `feature/article-filter` or `bugfix/login-error`.

## Commit Standards
- **Commit Frequency**: Commit changes regularly, ideally after each major code update.
- **Commit Message Format**: Follow this format for commit messages:
  - `[TYPE] Short description (Issue ID)`
  - Example: `[FEATURE] Add article search functionality (US_12)`

## Pull Requests
- Submit a pull request (PR) once your feature or bug fix is ready for review.
- Ensure all tests pass locally before opening a PR.
- PR should include:
  - A brief description of the changes.
  - Links to related issues or tasks.

## Code Review Process
- All PRs must be reviewed and approved by at least one other team member.
- Make sure that no critical bugs or linting errors remain before merging.

## Testing
- **Unit Tests**: Write unit tests for all new functionality using Jest.
- **Linting**: Ensure the code passes linting checks using ESLint.

## Continuous Integration (CI) and Deployment
- The project uses a CI/CD pipeline.
- Frontend code is deployed automatically to **Vercel** after successful merges into the `main` branch.
- Ensure all tests pass and there are no linting errors before deployment.
