# ScaleCalc

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

An offline-first, client-side web application for fast calculations, interactive SVG charts/gauges, and multi-currency insights — built with **Next.js 16**, **React 19**, **TypeScript**, **Tailwind CSS v4**, and **Framer Motion**.

---

## Features

- **Client-Side & Offline-First:** Calculations run directly in the browser with zero server round-trips.
- **Standard & Specialized Calculators:** Hero-integrated `StandardCalculator` plus dynamic `[slug]` routes for specialized calculators.
- **Visual Insights:** Interactive `SVGChart`, `SVGGauge`, and `CalculatorInsights` components.
- **Multi-Currency & Theme Support:** Built-in currency switching (`CurrencyContext`) and light/dark theme support (`next-themes`).
- **Mobile-First Responsive UI:** Optimized touch targets and layouts across desktop and mobile viewports.

---

## Tech Stack

- **Framework:** [Next.js 16](https://nextjs.org/) (App Router)
- **Language:** [TypeScript](https://www.typescriptlang.org/)
- **Styling:** [Tailwind CSS v4](https://tailwindcss.com/)
- **Animations & Icons:** [Framer Motion](https://www.framer.com/motion/), [Lucide React](https://lucide.dev/)

---

## Getting Started

### Prerequisites

- Node.js 20+
- npm (or pnpm / yarn / bun)

### Installation & Local Development

```bash
git clone https://github.com/rishiios/scalecalc.git
cd scalecalc
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build & Lint

```bash
npm run lint
npm run build
```

---

## Project Structure

```text
app/            # Next.js App Router pages, dynamic [slug] routes, sitemap, robots
components/     # UI components (StandardCalculator, CalculatorLayout, SVGChart, SVGGauge, etc.)
lib/            # Calculator definitions, currency context, and utilities
public/         # Static assets
```

---

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request or issue.

---

## Security

If you discover a security issue, please follow the reporting steps in [SECURITY.md](SECURITY.md).

---

## License

This project is licensed under the [MIT License](LICENSE).
