# App name

<!-- Replace the heading and the placeholders below when you create the repository. -->

Short description of what the app does and who uses it.

| | |
|---|---|
| Customer | Customer name, or "Shared" for apps used by several customers |
| Namespace | `Knowit.CustomerName.AppName` |
| Object ID range | 62100 – 63000 |
| Contact | Responsible developer or team |

## Getting started

1. Clone the repository and open `al.code-workspace` in VS Code.
2. Run `.AL-Go/localDevEnv.ps1` to create a local development container, or `.AL-Go/cloudDevEnv.ps1` to create an online sandbox.
3. Download symbols and start developing.

The first time, create the app with the **Create a new app** workflow under the **Actions** tab on GitHub.

## Guidelines

This repository follows the [Knowit AL Development Guidelines](https://github.com/kbsbc/AL-Development-Guidelines), including trunk-based development: all changes reach `main` through short-lived branches and pull requests.

Built and deployed with [AL-Go for GitHub](https://aka.ms/AL-Go).
