# CampusPlug — Public Project Portfolio

**CampusPlug** is an early-stage, AI-assisted campus marketplace designed to help students discover products, food, accommodation, services and other student-relevant offers within their campus community.

The initial target market is students at the **University for Development Studies (UDS), Tamale, Ghana**. The long-term ambition is to validate the marketplace at UDS before considering expansion to other universities in Ghana.

This portfolio documents the product concept, problem being explored, founder's contribution, collaborative development approach, technical architecture, current capabilities and future roadmap.

**Project status:** Active development / working prototype. CampusPlug has not yet launched as a fully operational production marketplace.

## Screenshots

The [`screenshots/`](screenshots/) folder contains selected captures of the current product interface:

- Homepage — mobile and desktop
- Marketplace search
- Seller listing form
- Product details — seller identity and contact information redacted
- Shopping cart
- Account overview
- Performance dashboard

These screenshots demonstrate interface development. They are not evidence of verified transactions, user adoption, revenue or production readiness.

## Technology stack

The current application uses:

- **Next.js 16** — application framework and routing
- **React 19** — user interface
- **TypeScript** — application development and type safety
- **Tailwind CSS 4** — styling and responsive layouts
- **Supabase** — authentication and backend services
- **PostgreSQL** — relational database
- **OpenAI SDK** — installed as a foundation for future AI integration; no live AI assistant is currently deployed

## Project documentation

- [Product Case Study](CASE-STUDY.md) — product problem, founder contribution, development process, capabilities, limitations and roadmap.
- [System Architecture](ARCHITECTURE.md) — overview of the application's technical structure and backend services.
- [Product Screenshots](screenshots/) — selected interface captures.

## Current limitations

CampusPlug remains under active development. Important outstanding work includes:

- Checkout and payment processing are not implemented. The cart currently indicates that checkout is coming soon.
- Dashboard activity metrics and estimated sales values are not verified payment revenue.
- Security improvements and testing are ongoing; the application has not undergone an independent security audit.
- Account deletion and other sensitive workflows require further backend review and end-to-end testing.
- AI integration is at an early foundation stage. The presence of the OpenAI SDK does not mean a live AI assistant or autonomous agent is deployed.

## Founder and development contribution

The project was initiated and is led by its founder, serving as **Founder and Product Lead**.

Responsibilities include identifying the marketplace opportunity, defining the product vision, establishing requirements, prioritising features, making product decisions, testing functionality, identifying issues and directing iterative improvements.

ChatGPT served as an **AI software development partner**, supporting architecture, frontend and backend implementation, Supabase integration, debugging, technical explanations and documentation across multiple development sessions.

The project should be understood as human-led, AI-assisted product development rather than solo software engineering or a one-prompt code-generation exercise.

---

**CampusPlug — Connecting Campus Communities Through a Dedicated Marketplace.**