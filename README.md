# 🚀 Simple Automation Framework (TypeScript + Cypress)

A lightweight and scalable end-to-end test automation framework built using **TypeScript** and **Cypress**. This framework is designed to help you quickly write, run, and maintain automated UI tests.

---

## 📦 Prerequisites

Ensure the following tools are installed on your system:

- [Visual Studio Code (VSCode)](https://code.visualstudio.com/)
- [Node.js](https://nodejs.org/)
- [Git](https://git-scm.com/)

---

## ⚙️ Setup Instructions

Follow the steps below to set up the framework:

1. **Clone the Repository**

   ```bash
   git clone https://github.com/JaroslavJanosik/TypeScriptCypressProject.git
   ```

2. **Open the Project in VSCode**

   Launch Visual Studio Code and open the cloned project folder.

3. **Install Dependencies**

   Open the terminal in the root of the project and run:

   ```bash
   npm install
   ```

---

## 🚀 Running Tests

You can execute tests using one of the following options:

- **Run all tests in headless mode (CLI-friendly, for CI/CD):**

  ```bash
  npx cypress run
  ```

- **Open Cypress Test Runner (interactive GUI):**

  ```bash
  npx cypress open
  ```

---

## 🧪 Sample Test Case (Gherkin Format)

```gherkin
Feature: Seznam Email - Send Email

  Scenario: Sending an email with an attachment
    Given the user is logged into the application
    When the user sends an email with an attachment
    Then the email should be sent successfully
    And the recipient should receive the email
```

---

## 📁 Project Structure

```bash
.
├── cypress/
│   ├── downloads/         # Directory where downloaded files are stored during tests
│   ├── e2e/               # End-to-end test specifications written in Cypress
│   ├── fixtures/          # Static test data used for mocking responses or input values
│   ├── support/           # Custom commands and global configuration for test execution
├── credentials.json       # OAuth2 credentials for authentication with Google APIs
├── token.json             # OAuth2 access and refresh tokens for Google API sessions
├── cypress.config.ts      # Cypress configuration file in TypeScript (base URL, retries,etc.)
├── package.json           # Node.js dependencies, scripts, and project metadata
├── tsconfig.json          # TypeScript compiler configuration
└── README.md              # Project documentation and usage instructions
```
