<div align="center">
  <img src="[https://raw.githubusercontent.com/JeremiaXavier/spiderclient/main/public/icon.png](https://github.com/JeremiaXavier/spiderclient/blob/main/public/icon.png)" alt="Spider Logo" width="120" height="120" />
  
  # Spider
  **Weave APIs. Build Faster.**

  <p>A lightning-fast, privacy-first, local desktop alternative to Postman.</p>

  [![Version](https://img.shields.io/github/v/release/JeremiaXavier/spiderclient?color=orange&style=for-the-badge)](https://github.com/JeremiaXavier/spiderclient/releases)
  [![License](https://img.shields.io/badge/License-Proprietary-red.svg?style=for-the-badge)](LICENSE)
  [![OS Support](https://img.shields.io/badge/OS-Windows%20%7C%20macOS%20%7C%20Linux-brightgreen?style=for-the-badge)](#)
  
  [Download App](https://github.com/JeremiaXavier/spiderclient/releases/latest) • [Documentation](#) • [Report a Bug](https://github.com/JeremiaXavier/spiderclient/issues)
</div>

---

## ⚡ Why Spider?

Spider is a cross-platform API development and testing client built for developers who want a clean, blazing-fast workspace without sacrificing privacy. Unlike cloud-heavy tools, Spider runs completely natively on your machine.

* **Privacy-First & Local:** Your API collections, environments, and history are stored entirely on your local disk as Git-friendly JSON files. No forced cloud syncing.
* **Zero CORS Restrictions:** Requests are dispatched natively using Node.js (`undici`), bypassing all browser CORS restrictions so you can seamlessly test local environments.
* **Workspace Isolation:** Organize your projects cleanly with dedicated Workspaces. Switch between them instantly.
* **Postman Compatible:** Built-in support for the `pm.*` API and Chai assertions for your Pre-request and Test scripts.
* **Pro Editor:** Powered by the Monaco Editor (the exact same engine as VS Code) for writing JSON bodies, GraphQL queries, and JavaScript tests.
* **Intelligent Themes:** Seamlessly switch between Dark mode, Light mode, or System Default to match your IDE.

## 📥 Download & Install

Spider is compiled automatically via GitHub Actions and is available for all major operating systems.

- **[Windows (.exe)](https://github.com/JeremiaXavier/spiderclient/releases/latest)**
- **[macOS (.dmg)](https://github.com/JeremiaXavier/spiderclient/releases/latest)**
- **[Linux (.AppImage / .deb)](https://github.com/JeremiaXavier/spiderclient/releases/latest)**

*(Or simply download the latest release directly from the [Releases page](https://github.com/JeremiaXavier/spiderclient/releases).)*

## 🛠️ Tech Stack

Spider is built using modern web technologies packaged into a lightweight Electron shell:

- **Framework:** Electron v33
- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS
- **Code Editor:** Monaco Editor
- **HTTP Engine:** Node.js `undici`
- **Auth / Licensing:** Firebase Auth

## 💻 Developer Setup

If you want to contribute to Spider or build it from source:

```bash
# 1. Clone the repository
git clone https://github.com/JeremiaXavier/spiderclient.git
cd spiderclient

# 2. Install dependencies
npm install

# 3. Start the development server
npm run dev
```

To build production binaries locally:
```bash
npm run build         # For your current OS
npm run build:win     # For Windows
npm run build:linux   # For Linux
```

## 📚 Documentation

The full documentation website source is located in the `/docs` folder (built with Next.js). You can run it locally:
```bash
cd docs
npm install
npm run dev
```

## 🤝 Contributing

Contributions, issues, and feature requests are highly welcome! Feel free to check the [issues page](https://github.com/JeremiaXavier/spiderclient/issues).

---
<div align="center">
  <sub>Built with ❤️ by developers, for developers.</sub>
</div>
