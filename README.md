# Prompt Studio

Fill in a short form and get a structured JSON prompt on your clipboard, ready to paste into Cursor or any other AI tool.

[![Prompt Studio in dark mode: persona, goal, temperature slider, output format, context and steps fields](docs/prompt-studio.jpg)](https://davibragaba.github.io/Prompt-Json/)

**[Live demo](https://davibragaba.github.io/Prompt-Json/)**

[![Live demo: GitHub Pages](https://img.shields.io/badge/live%20demo-GitHub%20Pages-2563eb?logo=github&logoColor=white)](https://davibragaba.github.io/Prompt-Json/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
![HTML5 and vanilla JavaScript](https://img.shields.io/badge/HTML5%20%2B%20vanilla%20JS-no%20framework-E34F26?logo=html5&logoColor=white)
![Dependencies: none](https://img.shields.io/badge/dependencies-none-success)

## What it is

Prompt Studio is a single-page web app that turns a short form into a structured JSON prompt. You set a persona, a goal, a temperature, an output format, the context, step-by-step tasks and constraints. One click copies a versioned JSON document (v2.0) to the clipboard, ready to paste into the Cursor chat or any other AI tool. It runs entirely in the browser, with no backend and no dependencies. The interface is in Brazilian Portuguese and the JSON keys are in English.

## Highlights

- **A fixed, versioned schema.** Every prompt comes out as JSON v2.0 with a `config` block (role, goal, temperature, output format) and a `prompt_details` block (context, execution steps, constraints).
- **One click to generate and copy.** The button writes the JSON to the clipboard through the browser Clipboard API and confirms with an alert.
- **Seven inputs.** Persona, goal, temperature, output format (JSON, Markdown / Docs, pure code block or bullet list), context, step-by-step tasks and constraints.
- **Lists become arrays.** One step or constraint per line becomes one array entry; lines are trimmed and blank lines are dropped. An empty persona or goal falls back to a default.
- **Guidance and themes.** The temperature slider (0 to 1, step 0.1, default 0.7) has an explanation tooltip (low for code and facts, high for brainstorming), and a button switches between the dark theme (default) and the light theme.
- **Nothing to install, nothing sent.** One static `index.html` with inline CSS and JavaScript: no framework, no build step, and no network requests from the page code, so what you type stays in the browser.

## How it works

The app is one static page, served by GitHub Pages from the `main` branch. When you click the button, `generatePrompt()` reads the form, splits the steps and constraints text areas into arrays, builds one object and writes it to the clipboard as formatted JSON.

```mermaid
flowchart LR
    A["Form<br/>persona, goal, temperature,<br/>format, context, steps, constraints"] --> B["generatePrompt()"]
    B --> C["JSON v2.0<br/>JSON.stringify(data, null, 2)"]
    C --> D["Clipboard<br/>navigator.clipboard.writeText"]
    D --> E([Paste into the chat])
```

To use it:

1. Open the [live demo](https://davibragaba.github.io/Prompt-Json/) (or `index.html` in a browser).
2. Fill in the fields.
3. Click **GERAR E COPIAR PARA O CURSOR** ("generate and copy for Cursor").
4. Paste the JSON into the chat.

### Example

With these inputs:

| Field | Value |
|---|---|
| Persona | Senior Software Architect |
| Goal | Design a REST API for order tracking |
| Temperature | 0.3 |
| Output format | Markdown / Docs |
| Context | Greenfield service on Node.js and PostgreSQL. |
| Steps (one per line) | Analyze the requirements / Propose the endpoints / Write the OpenAPI spec |
| Constraints (one per line) | Do not add a message queue / Keep every endpoint under /v1 |

the page copies this JSON:

```json
{
  "version": "2.0",
  "config": {
    "role": "Senior Software Architect",
    "goal": "Design a REST API for order tracking",
    "temperature": 0.3,
    "output_format": "Markdown"
  },
  "prompt_details": {
    "context": "Greenfield service on Node.js and PostgreSQL.",
    "execution_steps": [
      "Analyze the requirements",
      "Propose the endpoints",
      "Write the OpenAPI spec"
    ],
    "constraints": [
      "Do not add a message queue",
      "Keep every endpoint under /v1"
    ]
  }
}
```

## Tech stack

- **Markup and style:** HTML5 and CSS3, with custom properties for the dark and light themes and CSS Grid for the layout.
- **Logic:** vanilla JavaScript and the browser Clipboard API. No framework, no bundler, no package manager.
- **Hosting:** GitHub Pages, serving `main`.

## Run locally

There is nothing to install or build.

```sh
git clone https://github.com/DaviBragaBA/Prompt-Json.git
cd Prompt-Json
python3 -m http.server 8000
```

Then open `http://localhost:8000` in a browser. Opening `index.html` directly works too.

## Project structure

```
Prompt-Json/
├── index.html              # the whole app: markup, CSS and JavaScript
├── docs/
│   └── prompt-studio.jpg   # screenshot used in this README
├── CONTRIBUTING.md         # how to contribute + mandatory security rules
├── AGENTS.md               # pointer for AI coding agents
├── SECURITY.md             # how to report a vulnerability
├── LICENSE                 # MIT
└── README.md
```

## Author

**Davi Braga**, Business Analyst at Nubank · Software engineer in applied AI

- Portfolio: [davi-braga-portfolio.vercel.app](https://davi-braga-portfolio.vercel.app)
- GitHub: [DaviBragaBA](https://github.com/DaviBragaBA)

## License

[MIT](LICENSE)
