# NovaTech Solutions

Demo project for the **Advanced Claude Code** course on Pluralsight.

NovaTech Solutions is a fictional tech consultancy website built with plain HTML, CSS, and JavaScript — intentionally framework-free to keep the focus on Claude Code features.

## Prerequisites

- Node.js 18+
- Git
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed

## Quick Start

```bash
# Clone the repository
git clone https://github.com/nyisztor/novatech-demo.git
cd novatech-demo

# Install dependencies
npm install

# Start the local dev server
npm run dev
```

Once the server is running, open: `http://localhost:3000/pages/index.html`

## Available Scripts

Run all commands from the project root:

```bash
npm run dev           # Start local dev server (port 3000)
npm run lint          # Run ESLint on src/js/
npm run lint:fix      # Run ESLint and auto-fix issues
npm run format        # Format all HTML, CSS, and JS with Prettier
npm run format:check  # Check formatting without writing changes
npm run test          # Run all tests (unit + E2E)
npm run test:unit     # Run Node.js unit tests
npm run test:e2e      # Run Playwright end-to-end tests
npm run test:e2e:ui   # Run Playwright tests with interactive UI
```

## Tech Stack

- **HTML5** — Semantic markup (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`)
- **CSS3** — Custom properties (design tokens), BEM naming, mobile-first layout
- **JavaScript** — ES6 modules with named exports, no global variables
- **Testing** — Playwright (E2E) and Node.js built-in test runner (unit)
- **Tooling** — ESLint, Prettier, `serve`

## Project Structure

```
novatech-demo/
├── src/
│   ├── pages/                  # HTML pages
│   │   ├── index.html          # Homepage
│   │   ├── services.html       # Services
│   │   ├── portfolio.html      # Portfolio
│   │   ├── team.html           # Team
│   │   └── contact.html        # Contact
│   ├── css/
│   │   ├── variables.css       # Design tokens (colors, spacing, typography)
│   │   ├── base.css            # Global resets and base styles
│   │   ├── components.css      # Shared component styles
│   │   └── pages/              # Per-page stylesheets
│   │       ├── home.css
│   │       ├── services.css
│   │       ├── portfolio.css
│   │       ├── team.css
│   │       └── contact.css
│   └── js/
│       ├── navigation.js       # Mobile nav toggle (initNavigation)
│       ├── contact-form.js     # Form submission handling (initContactForm)
│       ├── portfolio-filters.js# Portfolio category filters (initPortfolioFilters)
│       └── validation.js       # Form validation helpers (validateField, validateForm, isValidEmail, isValidPhone)
├── tests/
│   ├── unit/
│   │   └── validation.test.js  # Unit tests for validation.js
│   └── e2e/
│       ├── navigation.spec.js  # E2E tests for site navigation
│       └── contact-form.spec.js# E2E tests for contact form
├── docs/
│   ├── api-spec.md             # Internal API documentation
│   └── figma-spec.md           # Design spec reference
├── .claude/                    # Claude Code configuration
│   ├── agents/                 # Subagent definitions
│   ├── skills/                 # Custom skills
│   ├── commands/               # Slash commands
│   ├── enterprise-templates/
│   └── settings.json           # Hooks configuration
├── .mcp.json                   # MCP server configuration
├── CLAUDE.md                   # Project conventions for Claude Code
└── package.json
```

## Course Modules

This project is the hands-on environment for these course modules:

| Module | Feature | Key Files |
|--------|---------|-----------|
| 1 | MCP Server Integration | `.mcp.json` |
| 2 | Subagents | `.claude/agents/` |
| 3 | Git Worktrees | `scripts/setup-worktrees.sh` |
| 4 | Enterprise Features | `.claude/enterprise-templates/` |
| 5 | Agent Skills | `.claude/skills/` |
| 6 | Hooks | `.claude/settings.json` |

## Optional: Figma Designs

For the Figma MCP integration modules, you can duplicate the NovaTech designs to your own Figma account:

[NovaTech Solutions Figma file](https://www.figma.com/design/UZ2t3sc5vi2cn9MXHkOfLY/NovaTech-Solutions?node-id=1-2&p=f) (requires a free Figma account)

## Optional: API Tokens

To use the GitHub and Figma MCP servers, set the following environment variables:

**macOS / Linux:**
```bash
export GITHUB_TOKEN=your_github_token
export FIGMA_ACCESS_TOKEN=your_figma_token  # only needed for the remote Figma MCP server
```

**Windows (PowerShell):**
```cmd
setx GITHUB_TOKEN "your_github_token"
setx FIGMA_ACCESS_TOKEN "your_figma_token"
```

- GitHub tokens: https://github.com/settings/tokens (scopes: `repo`, `read:org`)
- Figma tokens: https://www.figma.com/settings → Personal access tokens

## Viewing Hidden Files

The project uses a `.claude/` directory that is hidden by default on most operating systems.

| Environment | How to show hidden files |
|-------------|--------------------------|
| macOS Finder | `Cmd + Shift + .` |
| Windows Explorer | View → Show → Hidden items |
| VS Code | Visible by default |
| Linux file manager | `Ctrl + H` or View → Show Hidden Files |
| Any terminal | `ls -la` |

## Git Workflow

- `main` — Production-ready code
- `feature/*` — New features
- `bugfix/*` — Bug fixes

Commit message format: `type: description`
- `feat: add contact form validation`
- `fix: correct mobile nav toggle`
- `docs: update README setup instructions`

## License

MIT
