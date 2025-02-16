# Orca Editor Wiki

Welcome to the Orca Editor Wiki! This resource is designed to provide an in-depth look at the project's architecture, features, and technologies. Whether you’re a contributor, a user, or just curious about the inner workings of this cutting-edge, browser-based development environment, this wiki will guide you through everything you need to know.

---

## Table of Contents

1. [Introduction](#introduction)
2. [Overview](#overview)
3. [Architecture & Components](#architecture--components)
    - [Project Structure](#project-structure)
    - [Key Components](#key-components)
4. [Features](#features)
5. [How It Works](#how-it-works)
6. [Technologies Used](#technologies-used)
7. [Development & Contribution](#development--contribution)
8. [Roadmap & Future Enhancements](#roadmap--future-enhancements)
9. [FAQ](#faq)
10. [References](#references)

---

## Introduction

**Orca Editor** is a modern, browser-based code editor that delivers a complete development experience directly within your web browser. Designed to run Node.js and Python applications in a sandboxed environment, Orca Editor eliminates the need for local installations and complex configurations. Its robust feature set makes it ideal for rapid prototyping, learning, and full-scale application development.

---

## Overview

Orca Editor leverages the **WebContainer API** to simulate a full Node.js and Python ecosystem inside your browser. With an intuitive user interface built using **React.js** and **TypeScript**, it integrates powerful tools like the **Monaco Editor** for code editing and **Xterm.js** for terminal interactions. The application supports live code execution, an integrated file explorer, hot reloading, and much more—all designed to enhance productivity and streamline the development workflow.

---

## Architecture & Components

### Project Structure

The project is organized into several key directories and files that separate concerns and facilitate scalability:

- **Root Files:**  
  Configuration files such as `package.json`, `tsconfig.json`, and `vite.config.ts` define the build and development environment.
  
- **Public Folder:**  
  Contains static assets and the main `index.html` that bootstraps the application.
  
- **Src Folder:**  
  Houses the core application logic, including:
  - **App.tsx:** Entry point for the main React component.
  - **Components:** Contains modular UI components like `Editor.tsx`, `Terminal.tsx`, `Navbar.tsx`, `Output.tsx`, and more.
  - **Store & Utils:** Provide state management (using Zustand) and utility functions (e.g., file system operations, zip file creation).

### Key Components

- **Editor:**  
  Integrates the Monaco Editor to provide a feature-rich code editing experience, complete with syntax highlighting, code completion, and error detection.

- **Terminal:**  
  Powered by Xterm.js, this component simulates a command-line interface, allowing users to interact with the in-browser environment.

- **Navbar & Sidebar:**  
  These components enhance navigation and accessibility, providing quick access to project functionalities and file management.

- **Output Panel:**  
  Displays runtime logs and execution results, giving users immediate feedback on their code.

- **Resizable Layouts:**  
  Custom splitter components (e.g., `SampleSplitter.tsx`) allow users to adjust the size of various panels for a personalized workspace.

---

## Features

- **In-Browser Code Execution:**  
  Execute both Node.js and Python applications directly in the browser within a secure, isolated environment.

- **Real-Time Code Editing:**  
  Benefit from an interactive coding experience with live syntax checking, auto-completion, and instant error detection.

- **Integrated Terminal:**  
  Use an embedded terminal to run commands, manage processes, and view execution logs in real time.

- **Virtual File System:**  
  Organize and manage your project files seamlessly with a built-in file explorer.

- **Instant Preview & Hot Reload:**  
  Witness immediate updates in your application as you code, without the need for manual refreshes.

- **NPM Package & Python Module Support:**  
  Extend your projects by installing npm packages or leveraging popular Python libraries within the browser.

- **Responsive, Modular Layout:**  
  Customize your workspace with adjustable panels for the editor, terminal, and output, tailored to your coding style.

---

## How It Works

Orca Editor creates a virtualized development environment by harnessing the **WebContainer API**. This technology allows the application to run a fully-featured Node.js and Python runtime directly in your browser. When you write and save your code, the following process occurs:

1. **Code Compilation & Execution:**  
   The written code is dynamically compiled and executed within the sandboxed runtime.
   
2. **Live Feedback:**  
   The integrated terminal and output panel provide immediate feedback, including error logs, console outputs, and live application previews.

3. **File Management:**  
   The virtual file system lets you create, modify, and organize project files, which can be bundled (e.g., downloaded as a ZIP archive) when needed.

This real-time interaction and rapid feedback loop significantly enhance the development experience, making it ideal for both rapid prototyping and educational purposes.

---

## Technologies Used

- **WebContainer API:**  
  Simulates in-browser Node.js and Python environments, enabling secure, isolated code execution.

- **React.js:**  
  Powers the dynamic, component-based user interface.

- **TypeScript:**  
  Provides static typing, increasing code reliability and developer productivity.

- **Monaco Editor:**  
  Delivers a comprehensive, feature-rich code editing experience.

- **Xterm.js:**  
  Implements an in-browser terminal for executing commands and managing processes.

- **Express.js & Node.js:**  
  Underpin the JavaScript/TypeScript runtime environment.

- **Python Runtime:**  
  Supports the execution of Python scripts, expanding the platform's versatility.

- **Web Workers:**  
  Enhance performance by offloading intensive tasks to background threads.

---

## Development & Contribution

### Development Environment

Developers interested in contributing to Orca Editor can work with a modern development stack configured through Vite, ESLint, and TypeScript. The modular architecture and clear separation of concerns make it easy to add new features or improve existing functionality.

### Contributing Guidelines

- **Code Style & Standards:**  
  Follow the established code style as defined by ESLint and TypeScript configurations.
  
- **Pull Requests:**  
  Submit pull requests for new features, bug fixes, or documentation improvements.
  
- **Issue Tracking:**  
  Report bugs and request features through the project's issue tracker on GitHub.

For detailed instructions on setting up the development environment, refer to the `CONTRIBUTING.md` file in the repository.

---

## Roadmap & Future Enhancements

Orca Editor is an evolving project with many exciting improvements on the horizon:

- **Enhanced Language Support:**  
  Expanding runtime environments to support additional languages and frameworks.
  
- **Improved User Interface:**  
  Continued refinement of the UI/UX for an even more intuitive experience.
  
- **Collaboration Features:**  
  Real-time collaborative editing and multi-user support.
  
- **Performance Optimizations:**  
  Leveraging Web Workers and other techniques to further enhance performance.
  
- **Extended Plugin Ecosystem:**  
  Support for third-party plugins to extend functionality and integrate with other development tools.

---

## FAQ

**Q: Do I need to install anything locally to use Orca Editor?**  
A: No! Orca Editor runs entirely in your browser using modern Web APIs, so no local installation is required.

**Q: Which programming languages are supported?**  
A: Currently, Orca Editor supports both Node.js (JavaScript/TypeScript) and Python, with plans to expand language support in future releases.

**Q: Is my code secure within the editor?**  
A: Yes, the in-browser sandboxed environment provided by the WebContainer API ensures that your code runs in an isolated and secure environment.

**Q: Can I download my project?**  
A: Absolutely! Orca Editor includes functionality to bundle your project files into a downloadable ZIP archive.

---

## References

- [WebContainer API Documentation](https://webcontainer.io/)  
- [React.js Official Website](https://reactjs.org/)  
- [TypeScript Documentation](https://www.typescriptlang.org/)  
- [Monaco Editor GitHub](https://github.com/microsoft/monaco-editor)  
- [Xterm.js Documentation](https://xtermjs.org/)  
- [Express.js Website](https://expressjs.com/)  
- [WebContainer App on GitHub](https://github.com/jairayafranco/webcontainer-app)

---

*This wiki page is maintained by the Orca Editor team. For further questions or contributions, please refer to our GitHub repository and issue tracker.*
