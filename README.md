# MotionFolio

> An open-source animated portfolio starter for modern developers.

MotionFolio is an open-source animated portfolio starter built with React, Vite, Tailwind CSS, GSAP, Lenis, and an optional AI-powered terminal assistant.

It helps developers create creative and interactive portfolio websites faster through reusable animation patterns, centralized content data, project case studies, smooth scrolling, and customizable sections.

Instead of starting from scratch, you can fork the project, customize a few data files, replace the assets, and launch your own polished animated portfolio.

## Features

- **React + Vite** — Fast development server and optimized production builds.
- **Tailwind CSS** — Utility-first styling with the typography plugin.
- **GSAP Animations** — Smooth entrance animations, scroll effects, and micro-interactions.
- **ScrollTrigger** — Scroll-linked animations and pinned sections.
- **Lenis Smooth Scrolling** — Smooth scrolling integrated with GSAP and ScrollTrigger.
- **Reusable Animation Patterns** — Centralized animation utilities in `src/utils/gsapAnimate.jsx`.
- **Centralized Portfolio Data** — Update portfolio content without modifying layout components.
- **Project Case Studies** — Project gallery cards, detail pages, and modals.
- **Optional AI Terminal Assistant** — Local terminal commands with optional LLM-powered chat.
- **Responsive Design** — Optimized for mobile, tablet, and desktop devices.
- **Accessibility-Friendly Motion** — Respects the operating system's `prefers-reduced-motion` setting across CSS, JavaScript, Lenis, hero parallax, galleries, and shared GSAP utilities.

## Tech Stack

| Technology | Purpose |
| --- | --- |
| React 19 | UI library |
| Vite | Development server and build tool |
| Tailwind CSS | Styling |
| GSAP | Animation library |
| ScrollTrigger | Scroll-based animations |
| Lenis | Smooth scrolling |
| React Router | Client-side routing |
| react-markdown | Markdown rendering |
| lucide-react | Icon library |
| react-icons | Additional icons |

## Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/) 22 or newer
- npm 10 or newer
- Git

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/zickrian/Portfolio-dev.git
cd Portfolio-dev
```

### 2. Install dependencies

```bash
npm install
```

### 3. Start the development server

```bash
npm run dev
```

Open the URL provided by Vite, usually:

```text
http://localhost:5173
```

### 4. Build for production

```bash
npm run build
```

The production build will be generated in the `build/` directory.

### 5. Preview the production build

```bash
npm run preview
```

### 6. Run the pre-deployment check

```bash
npm run check
```

This command builds the project and audits production dependencies.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run start` | Alias for the development server |
| `npm run build` | Create a production build in `build/` |
| `npm run preview` | Preview the production build locally |
| `npm run check` | Build the project and audit production dependencies |

## Environment Variables

The AI terminal assistant is optional.

Local terminal commands such as `help`, `ls`, and `cat <slug>` work without an API key. AI-powered chat is enabled only when a valid API key is available.

### Configure the AI assistant

Create a `.env` file in the project root:

```env
VITE_CEREBRAS_API_KEY=your_key_here
```

For backward compatibility, the project also supports the legacy environment variable:

```env
REACT_APP_CEREBRAS_API_KEY=your_key_here
```

### Security Warning

**Never expose private API keys in frontend code or environment variables that are bundled into the client.**

Vite exposes variables prefixed with `VITE_` to the browser. The legacy `REACT_APP_` variable used by this project is also read by the frontend, so it must be treated as publicly exposed.

The direct API call in `src/services/cerebras.js` is intended for demonstration purposes only.

For production deployments, route AI requests through a server-side or serverless proxy that securely stores the API key as a server secret.

For more information, see:

- [AI Terminal Documentation](docs/ai-terminal.md)
- [Security Guidelines](SECURITY.md)

**Notes:**

- Without an API key, local terminal commands remain available.
- AI-powered responses are disabled when no API key is configured.
- Restart the development server after changing your `.env` file.

## Customization Guide

Most portfolio content can be customized without modifying the layout or animation code.

For detailed instructions, see the [Customization Guide](docs/customization.md).

### Main Configuration Files

| File | Description |
| --- | --- |
| `src/data/portfolioData.js` | Profile, experience, tech stack, projects, achievements, and capabilities |
| `src/data/examplePortfolioData.js` | Generic placeholder content and example data |
| `src/data/projectMeta.js` | Project gallery card metadata |
| `src/data/projectDetailsData.js` | Project case study details |
| `src/data/sectionRegistry.js` | Navigable portfolio sections used by the navbar and chat |
| `src/projectDetails/projectRegistry.js` | Custom project detail route registration |
| `tailwind.config.js` | Tailwind theme configuration |
| `src/index.css` | Global styles, colors, and typography |
| `src/utils/gsapAnimate.jsx` | Reusable animation patterns |
| `src/components/ChatWidget.jsx` | Local terminal commands and chat behavior |
| `src/services/aiContext.js` | AI assistant context and persona |
| `src/services/cerebras.js` | Cerebras API integration |

### Add a New Project

1. Add the project card metadata to `src/data/projectMeta.js`.
2. Add the corresponding project details to `src/data/projectDetailsData.js`, using the same `slug`.
3. Optionally, create a custom project detail component in `src/projectDetails/`.
4. Register the custom component in `src/projectDetails/projectRegistry.js`.

### Add a New Section

1. Add the section to `src/data/sectionRegistry.js`.
2. Ensure the rendered section component has a matching `elementId`.
3. The chat widget and intent router will automatically recognize the registered section.

## Project Structure

```text
.
├── index.html
├── public/                  # Static assets, images, CV, and favicon
├── docs/                    # Customization, AI terminal, and roadmap docs
├── src/
│   ├── components/          # UI sections and widgets
│   │   └── projects/        # Project gallery and detail modal
│   ├── data/                # Centralized portfolio and example data
│   ├── hooks/               # Custom hooks, including Lenis
│   ├── pages/               # Route-level pages
│   ├── projectDetails/       # Custom project detail components and registry
│   ├── services/             # AI context, Cerebras client, and intent router
│   └── utils/                # Reusable animation and easing utilities
├── tailwind.config.js
├── vite.config.js
└── build/                    # Generated production output
```

## Roadmap

See the [Roadmap](docs/roadmap.md) for the full list of planned improvements.

Highlights include:

- Add a template mode with a sample data toggle.
- Introduce multiple theme presets.
- Improve `prefers-reduced-motion` support.
- Extract reusable animation hooks.
- Add more portfolio section examples.
- Provide a serverless proxy example for the AI assistant.
- Add an accessibility audit checklist.
- Create a performance optimization guide.

## Contributing

Contributions are welcome!

Before contributing, please read the following guidelines:

- [Contributing Guide](CONTRIBUTING.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)

### Good First Contributions

- Add a new theme preset.
- Create a reusable animation pattern.
- Improve accessibility or `prefers-reduced-motion` support.
- Add an example serverless proxy for the AI assistant.

## Security

Environment variables prefixed with `VITE_` are exposed to the browser. The legacy `REACT_APP_` variable used by this project is also accessible to the client.

**Do not store private API keys in frontend code or client-side environment variables.**

For production AI integrations, use a server-side or serverless proxy to protect sensitive credentials.

For security guidance or to report a vulnerability, see [SECURITY.md](SECURITY.md).

## Deployment

MotionFolio can be deployed to any static hosting provider that supports Vite production builds, including:

- [Vercel](https://vercel.com/)
- [Netlify](https://www.netlify.com/)
- [Cloudflare Pages](https://pages.cloudflare.com/)
- [GitHub Pages](https://pages.github.com/)

Deploy the generated `build/` directory.

### SPA Routing Configuration

MotionFolio uses client-side routing. Configure your hosting provider to rewrite or redirect application routes to `index.html`.

Without a proper SPA fallback, directly accessing nested routes, such as project detail pages, may result in a `404` error.

## Troubleshooting

| Issue | Possible Solution |
| --- | --- |
| AI assistant is not responding | Check your `.env` file, verify the API key, and restart the development server |
| Local commands work but AI chat fails | Check for an invalid API key, rate limits, or network issues |
| Production build output is missing | Check the `build/` directory instead of `dist/` |
| GitHub statistics are empty | The public API may be rate-limited |
| Project detail routes return `404` | Configure an SPA rewrite or fallback to `index.html` |

## License

This project is licensed under the [MIT License](LICENSE).

Copyright (c) 2026 Rizky Dwi Isniyanto.
