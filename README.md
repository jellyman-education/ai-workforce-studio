# AI Workforce Studio

[Open the app](https://jellyman-education.github.io/ai-workforce-studio/)

An interactive browser-based AI workforce design tool. Configure a business, browse its proposed organisation and employee profiles, map workflows, build a business plan and export a workforce kit.

## Features
- 9 business configuration dropdowns and company context
- Interactive organisation chart, searchable and editable agent directory
- Four cross-division workflows with approval checkpoints
- Business plan and 90-day roadmap with progress tracking
- Four selectable themes
- Complete ZIP export with agent Markdown instructions, business plan, workflows, organisational structure and JSON

The current version uses deterministic planning templates, not a live LLM. Proposed agents are blueprints, not running agents. Review all plans with accountable humans before implementing. Local storage preserves your workspace on your browser; no external data is sent.

## Run locally
Open index.html in a modern browser or serve the folder with a static HTTP server. No backend, installation or API keys required.

## Source
- index.html – app shell
- style.css – visual design and responsive themes
- engine.js – business and workforce planning rules
- app.js – navigation, profiles, local storage and exports
