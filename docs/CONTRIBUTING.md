# Contributing to GuardEx

We welcome contributions! Please read our guidelines before submitting a pull request.

## Getting Started

- Fork the repository.
- Create a new branch for your feature or bug fix.
- Install development dependencies:
  ```bash
  pip install -e ".[dev,local]"
  ```
- Run the test suite:
  ```bash
  pytest -q
  ```

## How to Contribute

- **Bug Reports**: Open an issue with a clear description and steps to reproduce.
- **Feature Requests**: Propose new features via an issue before implementation.
- **Pull Requests**:
  - Follow the existing code style (`black`, `ruff`).
  - Include tests for new functionality.
  - Update documentation if needed.
  - Reference the related issue in the PR description.

## Code Style

- Formatting: `black`
- Linting: `ruff`
- Type hints are required for public APIs.
- Docstrings should follow the Google style.

## License

By contributing, you agree that your contributions will be licensed under the Apache-2.0 license.
