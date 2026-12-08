---
title: "AI First VS Code Extension"
date: 2025-01-27
draft: false
description: "Companion VS Code extension for the AI First Programming book series. Access book examples, prompts, and code responses with zero token cost."
---

## AI First VS Code Extension

The **AI First Programming** VS Code extension is a companion tool for the book series that provides easy access to book examples, prompts, and code responses. The extension includes a Language Model Chat Provider that returns exact code examples from the books, allowing you to practice with AI features in VS Code without using your Copilot token quota. **Find Book Example** inserts the book's code into your file with or without Copilot.

### Features

- **Book Content Browser**: Navigate through book content organized by book, section, chapter, and example in a convenient sidebar tree view
- **Example Viewer**: View detailed prompts and code responses with syntax highlighting
- **Find Book Example**: Paste a prompt from the book and insert its code at your cursor, with or without Copilot
- **Copy Functionality**: Easily copy prompts and responses to use in your code editor
- **AI First Programming Model**: A chat model that returns exact code examples from the books
- **Language-Aware Matching**: Automatically matches prompts based on your active editor's programming language
- **Zero Token Cost**: Use the AI First Programming model without consuming your Copilot token quota

### Requirements

- Visual Studio Code version 1.104.0 or later
- For the chat model only: GitHub Copilot Chat, which is built into current VS Code (install the **GitHub Copilot Chat** extension on older versions). A GitHub sign-in is optional: the AI First model works signed out, and a personal Copilot Free account also works. The Books panel, the example viewer and Find Book Example need none of this.

### Installation

**[Install from the VS Code Marketplace →](https://marketplace.visualstudio.com/items?itemName=aifirstprogramming.ai-first-programming)**

Or search in VS Code: open the **Extensions** icon, type **"ai first programming"** or **"ai first book"**, and look for the extension published by **Stephen Chin, Cassandra Chin, and Jennifer Reif**.

After installation, you'll see a new icon in the sidebar with a picture of a book that has "A" and "I" on the pages. Click this icon to open the extension.

### Getting Book Code into Your File

#### Find Book Example (always works)

This works whatever your Copilot setup, and never uses AI credits:

1. Open the file you want the code in (a new untitled file is fine) and place your cursor, or select code to replace
2. Run **AI First: Find Book Example…** from the Command Palette, the editor's right-click menu, or with `Ctrl+Alt+Shift+B` (`Cmd+Alt+Shift+B` on Mac)
3. Paste the prompt from the book and press Enter
4. The matching book code opens beside your file. Choose **Insert** to add it at your cursor, **Copy**, or **Open in New Editor**

Matching uses your file's language, so a Python file gets the Python book's code. Insert is a normal edit: `Ctrl+Z` / `Cmd+Z` undoes it. If the file changed after the example was matched, nothing is inserted and you'll be asked to run the command again.

#### Browsing the Books

1. Click the **AI First Programming** icon in the sidebar (the book icon with "A" and "I")
2. Navigate **Books** → **Sections** → **Chapters** → **Examples**
3. Click an example to open it beside your editor, with its prompts and code responses

Each example has **Copy Prompt** and **Copy Response** buttons, and each response has an **Insert into Editor** button that puts the code into the last file you were editing after you confirm.

> **Tip**: We recommend always trying the prompt first, but don't hesitate to use the book response if needed!

### Using the AI First Model in VS Code Chat

VS Code's chat can send your prompt to the **AI First Programming** model instead of an AI model. You then practice the book's workflow, typing prompts into chat, and get exactly the code the book shows.

#### 1. Make the model visible

1. Run **Chat: Manage Language Models** from the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`)
2. Expand the **AI First** group and click the **eye icon** next to **AI First Programming**, so the row is bold

#### 2. Choose AI First wherever you chat

The model button at the bottom of each chat input shows which model will answer. Click it (or press `Ctrl+Alt+.` / `Cmd+Alt+.`) and choose **AI First Programming**.

Check that button whenever you start a chat. VS Code remembers a separate choice for the chat panel in each agent harness, for inline chat and for the Agents window, and a new chat can start on **Auto** or **Copilot Fusion**. Those are AI models: they write their own code instead of the book's, and with a Copilot account they count against your Copilot usage.

#### 3. Send the book prompt

**Chat panel** (`Ctrl+Alt+I` / `Ctrl+Cmd+I`, or the chat icon in the title bar):

- With the default **Copilot** agent harness, the book code appears in the chat. Hover over it and click **Insert At Cursor** (or press `Ctrl+Enter`, `Cmd+Enter` on Mac) to put it at your cursor exactly as printed. Avoid **Apply in Editor**: it asks a Copilot model to merge the code into your file, which can change or delete your existing lines.
- With the **Local** harness (chosen at the bottom of the chat input; VS Code is removing it in February 2027), the book code is inserted into your open saved file. Choose **Keep** or **Undo**.

**Inline chat** (`Ctrl+I` / `Cmd+I` in the editor): save your file first, as a `.py` or `.java` file (an empty file is fine). The book code is inserted at your cursor; choose **Keep** or **Undo**. In an untitled file the code is shown in the inline chat instead, with a reminder to use Find Book Example.

#### If AI First isn't in the model list

The Copilot agent harness only lists models from extensions while the VS Code setting `chat.agentHost.byokModels.enabled` is on. It is on by default, but it is marked experimental, so VS Code can turn it off. When it is off:

- signed out, a prompt fails with "Authentication is required to start a session"
- signed in, chat quietly switches to Copilot Fusion, which answers with AI-written code

Turn the setting on (restart VS Code if AI First still doesn't appear), or switch the chat to the **Local** harness while it exists. Find Book Example always works.

#### Things to know

- **AI usage**: the AI First model never calls an AI service. If you are signed in to GitHub, VS Code can still use Copilot models for its own background tasks, such as naming a chat. Use Find Book Example if you need a path that makes no AI calls at all.
- **Copilot Business or Enterprise**: if your Copilot access comes from an employer, your administrator's policies may hide models supplied by extensions, including this one. We have not tested those plans. Find Book Example works regardless.

#### Compatibility

| | Needs | Tested on |
|---|---|---|
| Books panel, example viewer, Find Book Example | VS Code 1.104 or later | 1.104 and 1.148 on Windows, macOS and Linux |
| AI First model in the chat panel and inline chat | VS Code with Copilot Chat; signed out or a personal Copilot plan | 1.148 |
| AI First model in the Agents window | A personal Copilot plan | 1.148 |

### Getting Started Walkthrough

When you first install the extension, VS Code will offer a getting started walkthrough that guides you through:
1. Inserting book code with Find Book Example
2. Exploring the book content
3. Opening examples
4. Copying example prompts
5. Making the AI First model visible in chat (optional)
6. Using the AI First model in chat (optional)

You can access this walkthrough anytime from the VS Code welcome page or by searching for "Get Started with AI First Programming" in the Command Palette.

### Keyboard Shortcuts

- **Inline chat**: `Cmd+I` (Mac) / `Ctrl+I` (Windows/Linux)
- **Model Selection**: `Cmd+Alt+.` (Mac) / `Ctrl+Alt+.` (Windows/Linux)
- **Find Book Example**: `Cmd+Alt+Shift+B` (Mac) / `Ctrl+Alt+Shift+B` (Windows/Linux)
- **Focus on AI First Books Panel**: Use the command `ai-first-programming.focus` or click the sidebar icon

### GitHub Repository

The extension is open source and available on GitHub:

**[View on GitHub →](https://github.com/aifirstprogramming/aifirstextension)**

You can report issues, contribute, or learn more about the extension's development.

### Support

For issues, questions, or contributions, please visit the [GitHub repository](https://github.com/aifirstprogramming/aifirstextension).

### Authors

This extension is created by the authors of the AI First Programming book series:

- **Stephen Chin** - @steveonjava
- **Cassandra Chin** - @Tingsters
- **Jennifer Reif** - @JMHReif

---

**Enhance your AI First learning experience with the VS Code extension!**

