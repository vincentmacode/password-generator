# Password Generator

A static web app that creates strong, random passwords in your browser. You choose the length and the character types, and it uses the Web Crypto API for randomness. Nothing is sent over the network.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Dependencies: none](https://img.shields.io/badge/dependencies-none-brightgreen)
[![Live demo](https://img.shields.io/badge/demo-live-00C7B7?logo=netlify&logoColor=white)](https://password-generator-green.netlify.app/)

[Live demo](https://password-generator-green.netlify.app/) · [Features](#features) · [Getting started](#getting-started) · [How it works](#how-it-works) · [Security](#security) · [License](#license)

**▶ [Try it live at password-generator-green.netlify.app](https://password-generator-green.netlify.app/)**. There's nothing to install: open the link and generate a password. It's served over HTTPS, so copying to the clipboard works.

[![The Password Generator with length and character-type options and a generated password](docs/screenshot.png)](https://password-generator-green.netlify.app/)

---

## Table of contents

- [Features](#features)
- [Getting started](#getting-started)
- [Usage](#usage)
- [Project structure](#project-structure)
- [How it works](#how-it-works)
- [Security](#security)
- [Deployment](#deployment)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

## Features

- **Adjustable length:** anywhere from 4 to 128 characters (12 by default).
- **Character types:** turn uppercase letters, lowercase letters, numbers and symbols on or off.
- **Every selected type included:** each password is guaranteed to contain at least one character from every type you selected.
- **Cryptographically secure:** randomness comes from `crypto.getRandomValues`, with rejection sampling so no character is more likely than another.
- **One-click copy:** copies to the clipboard, with a fallback for browsers that block the Clipboard API.
- **Ready on load:** a password is generated as soon as the page opens.
- **Private by design:** everything runs locally. Passwords are never stored or sent anywhere.
- **Zero dependencies:** three static files. It runs anywhere that can serve HTML.

## Getting started

### Prerequisites

- A current web browser.
- Optional: [Python 3](https://www.python.org/) or [Node.js](https://nodejs.org/), if you want to run a local web server.

### Installation

```bash
git clone https://github.com/vincentmacode/password-generator.git
cd password-generator
```

There is nothing to install.

### Running locally

Serving the folder over HTTP is best, because some browsers only allow clipboard access on `http://localhost` or HTTPS pages:

```bash
# Python 3
python3 -m http.server 8000

# or Node.js
npx serve .
```

Then open <http://localhost:8000> for Python, or the URL that `serve` prints.

You can also open `index.html` directly in your browser.

## Usage

Open the [live demo](https://password-generator-green.netlify.app/), or run it locally (see [Getting started](#getting-started)). Then:

1. Set **Password Length** (4–128).
2. Tick the character types you want.
3. Click **Generate Password**. The new password appears selected in the box.
4. Click **Copy to Clipboard**. The button briefly shows **Copied!**

You'll see a message if the length is out of range, or if no character type is selected.

## Project structure

```text
password-generator/
├── index.html        # Markup: length input, type checkboxes, output and buttons
├── styles.css        # Layout and colours
├── script.js         # Secure random helpers, generator and clipboard handling
├── docs/
│   └── screenshot.png
├── LICENSE
└── README.md
```

## How it works

`generatePassword()` in `script.js` builds each password in four steps:

1. **Pick the pools.** It collects the character sets you selected:

   | Type      | Characters                         |
   | --------- | ---------------------------------- |
   | Uppercase | `A`–`Z`                            |
   | Lowercase | `a`–`z`                            |
   | Numbers   | `0`–`9`                            |
   | Symbols   | ``~`!@#$%^&*()_-+={}[]\|:;<>.?/,`` |

2. **Guarantee variety.** It takes one random character from each selected pool.
3. **Fill the rest.** It draws the remaining characters from all the selected pools combined.
4. **Shuffle.** It mixes the result with a Fisher–Yates shuffle, so the guaranteed characters don't always sit at the start.

All random choices go through `getSecureRandomInt()`, described below.

## Security

- **Random source:** `getSecureRandomInt()` uses `window.crypto.getRandomValues`.
- **No modulo bias:** it uses rejection sampling, throwing away values that would make some characters slightly more likely than others.
- **Fallback:** it only falls back to `Math.random()` in very old browsers without the Web Crypto API. Every current browser has it.
- **Local only:** the page makes no network requests with your password. It isn't saved and disappears when you close or refresh the page.

If you find a security problem, please [open an issue](https://github.com/vincentmacode/password-generator/issues) rather than a public pull request with details.

## Deployment

The app is deployed on **Netlify** at <https://password-generator-green.netlify.app/>.

The app is fully static, so any static host works: GitHub Pages, Netlify, Vercel or Cloudflare Pages. Use HTTPS (all of these do by default) so the Clipboard API works.

**To host your own copy on GitHub Pages:**

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and the `/ (root)` folder, then click **Save**.
4. After a minute or two, the site is live at `https://<your-username>.github.io/password-generator/`.

## Roadmap

These are known limitations and ideas for improvement:

- [ ] Show a password-strength (entropy) meter.
- [ ] Add an option to exclude look-alike characters such as `0`/`O` and `l`/`1`.
- [ ] Replace `alert()` pop-ups with messages shown on the page.
- [ ] Remove the `Math.random()` fallback and show an error instead, so a weak password can never be produced.
- [ ] Add the missing closing `</body>` and `</html>` tags to `index.html`.
- [ ] Make the output box wider, so long passwords are easier to read.

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a branch: `git checkout -b feature/your-feature`.
3. Commit your changes with a clear message.
4. Push the branch and open a pull request that describes what changed and why.

Please keep the project dependency-free, and keep all randomness on `crypto.getRandomValues`.

## License

This project is licensed under the [MIT License](LICENSE).
