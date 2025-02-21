# 🛠️ Contributing to NXTChain

Thank you for considering contributing to NXTChain! We welcome contributions from the community and are excited to work with you. This guide will help you get started with contributing to the project.

## 💡 How to Contribute

### 🐛 Reporting Bugs

If you find a bug in the project, please create an issue on the GitHub repository with the following information:

- A clear and descriptive title
- A detailed description of the bug
- Steps to reproduce the bug
- Expected behavior
- Actual behavior
- Any relevant screenshots or logs

### 🌟 Suggesting Features

If you have an idea for a new feature, please create an issue on the GitHub repository with the following information:

- A clear and descriptive title
- A detailed description of the feature
- Any relevant use cases or examples

### 💻 Submitting Code Changes

To submit code changes, follow these steps:

1. **Make your changes**: Make the necessary changes in your local repository.
2. **Commit your changes**: Commit your changes with a clear and descriptive commit message:
    ```sh
    git add .
    git commit -m "Add feature X"
    ```
3. **Push your changes**: Push your changes to your forked repository:
    ```sh
    git push origin my-feature-branch
    ```
4. **Create a pull request**: Go to the original repository and create a pull request from your forked repository. Provide a clear and descriptive title and description for your pull request.
5. **Wait for review**: A maintainer or contributor will then review your pull request and (if needed) ask for any changes. If the code is reviewed, your branch will be merged into the main branch and your code will then be in the official repository.

## 🛠️ Development Guidelines

### 🖥️ Setting Up the Development Environment

To set up the development environment, follow these steps:

1. **Install Go**: Ensure you have Go 1.23.4 or later installed on your machine.
2. **Install dependencies**: Run the following command to install the project dependencies:
    ```sh
    go mod tidy
    ```

### 📝 Coding Standards

Please follow these coding standards when contributing to the project:

- Write clear and concise code
- Follow the existing code style and conventions
- Write comments and documentation where necessary

### ✅ Testing

Ensure that your changes do not break existing functionality by running the tests:

```sh
go test -v ./...
```

***


Thank you for your contributions! 🙌