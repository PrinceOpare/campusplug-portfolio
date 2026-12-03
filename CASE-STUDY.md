# CampusPlug — Product Case Study

## 1. Project Summary

CampusPlug is an early-stage campus marketplace designed to help students discover products, food, accommodation, services and other student-relevant offers within their campus community.

The initial target market is students at the University for Development Studies (UDS) in Tamale, Ghana. The longer-term ambition is to validate the model at UDS and expand carefully to other Ghanaian universities if student demand supports it.

**Project status:** Active prototype and ongoing product development.

**Project role:** Founder and Product Lead.

**Development approach:** Founder-led product development with ChatGPT as an AI software development partner.

## 2. The Problem

Students commonly use informal channels such as WhatsApp groups and personal networks to share items for sale and find services.

These channels can make discovery difficult. Product posts become mixed with unrelated conversations, information is scattered, and buyers may need to search through old messages or repeatedly ask for details.

CampusPlug explores whether a dedicated campus marketplace can make these offers easier to discover, browse and organise in one place.

This is the product hypothesis being tested, not a claim that all students experience the problem in the same way. User validation and adoption testing remain important next steps.

## 3. Product Concept and Target Users

CampusPlug brings campus-relevant listings into a searchable marketplace.

### Primary Users

**Student buyers**
- Browse available listings.
- Search for products and services.
- Compare listing information.
- Save interesting items.
- Add items to their cart.
- Contact sellers and negotiate.

**Student sellers and service providers**
- Create marketplace listings.
- Provide descriptions and prices.
- Select product categories.
- Upload product images.
- Share relevant contact and campus information.
- Communicate with potential buyers.

### Product Direction

CampusPlug is being developed around a mobile-friendly experience because students are likely to access campus services and listings through their phones.

A desktop experience is also available.

The initial focus is UDS, with future expansion dependent on evidence of product-market demand.

## 4. Current Product Capabilities

The current prototype includes interface and functionality for the following areas:

- **Marketplace homepage:** Main marketplace experience and category discovery.
- **Search and discovery:** Browsing and searching marketplace listings.
- **Product details:** Individual listing information and seller contact options.
- **Seller listing creation:** Forms for creating and submitting listings.
- **Shopping cart:** Cart management for selected items.
- **Saved items:** Saving interesting listings for later.
- **Account overview:** Personal account information and activity.
- **Profile settings:** Account and preference management.
- **Messaging:** Buyer–seller communication.
- **Notifications:** Notifications and related user preferences.
- **Performance dashboard:** Activity and seller-performance information.

The screenshots in the public portfolio demonstrate these interface areas.

These descriptions should not be interpreted as evidence that every workflow has been fully tested at production scale.

Checkout and payment processing are not implemented. Performance figures should not be interpreted as verified sales revenue or completed transactions.

## 5. Founder, Product Lead and Development Contribution

CampusPlug was initiated and led by its founder, who served as the **Founder and Product Lead**, working collaboratively with ChatGPT as an AI software development partner.

### The Founder's Contribution

Responsibilities included:

- Identifying the campus marketplace opportunity and defining the business concept.
- Establishing the product vision, target market and initial business model.
- Choosing UDS as the initial validation environment.
- Defining product requirements, user journeys and feature priorities.
- Making product, functionality and interface decisions.
- Directing the development process and determining implementation priorities.
- Reviewing proposed implementations and evaluating functionality.
- Running development commands and testing features.
- Identifying issues, reporting errors and participating in debugging.
- Learning the technologies and understanding the application as it evolved.
- Considering privacy, security, usability and future business requirements.

### ChatGPT's Contribution

ChatGPT served as an AI software development partner and provided support across:

- Software architecture and technical planning.
- Frontend development and interface implementation.
- Backend implementation and application functionality.
- Supabase integration and database-related development.
- Authentication and session-management implementation.
- Messaging and notification functionality.
- Code generation, modification and review.
- Debugging and troubleshooting.
- Technical explanations and development guidance.
- Documentation and project organisation.

The application was developed through sustained collaboration across multiple development sessions. It was not generated through a single prompt.

This case study does not claim that the founder independently authored every line of code. It documents a collaborative development process in which the founder led the product vision and decisions while ChatGPT contributed software development expertise and implementation support.

## 6. Collaborative AI-Assisted Software Development Approach

The development of CampusPlug followed an iterative, human-led and AI-assisted approach.

ChatGPT acted as a software development partner throughout the process.

The collaboration covered several areas:

### 6.1 Product Planning

The marketplace concept was translated into product requirements, user journeys, features and development priorities.

### 6.2 System Architecture

We explored the application structure, frontend organisation, backend functionality, database integration and authentication architecture.

### 6.3 Frontend Development

We worked on the marketplace interface, reusable components, navigation, responsive layouts, account screens and user interactions.

### 6.4 Backend Development

We worked on authentication, Supabase integration, database operations, application routes and server-side functionality.

### 6.5 Feature Implementation

Development included marketplace listings, search, product details, shopping cart functionality, messaging, notifications, account management and performance monitoring.

### 6.6 Debugging and Troubleshooting

The development process involved investigating errors, reviewing code, testing changes, correcting implementation issues and refining existing functionality.

### 6.7 Technical Learning

The founder participated in the development process to understand the technologies, development workflow and architectural decisions involved.

### 6.8 Documentation and Project Management

We documented the application architecture, product capabilities, development decisions, current limitations and future roadmap.

The process was iterative. The founder provided requirements, reviewed proposed implementations, executed commands, tested features, reported problems and directed subsequent improvements. ChatGPT provided technical guidance and contributed to implementation.

**Development model:** Human-led product development with ChatGPT as an AI software development partner.

## 7. Technology and Architecture

The current application stack includes:

| Technology | Purpose |
|---|---|
| Next.js 16 | Application framework and routing |
| React 19 | User interface |
| TypeScript | Application development and type safety |
| Tailwind CSS 4 | Styling and responsive interface development |
| Supabase | Backend services, authentication and database |
| PostgreSQL | Relational database |
| OpenAI SDK | Installed for future AI integration |

### Application Architecture

The application is organised around the Next.js App Router, reusable interface components, shared libraries and Supabase services.

The major architectural areas include:

**Frontend**
- Marketplace interface.
- Listing and search experiences.
- Account and profile screens.
- Messaging and notifications.

**Application Backend**
- Authentication callbacks.
- Session and account-status handling.
- Server-side application routes.
- Database operations.

**Backend Services**
- Supabase authentication.
- PostgreSQL database.
- Row Level Security policies.

### Early AI Foundation

The project includes an initial AI-engine abstraction consisting of:

- Shared request and response types.
- An AI provider interface.
- A mock AI provider.
- An engine function for generating responses through a provider.

This structure provides a foundation for future AI experimentation and provider integration.

The OpenAI SDK package is installed, but package installation alone does not establish a live model connection. A deployed AI assistant or autonomous agent is not currently available.

A conceptual architecture diagram is available in [ARCHITECTURE.md](ARCHITECTURE.md).

## 8. Implemented Areas Versus Unfinished Work

### Present in the Current Prototype

- Marketplace homepage and category discovery.
- Listing search and browsing.
- Product detail interfaces.
- Seller listing creation.
- Shopping cart functionality.
- Saved listings.
- Account overview and profile settings.
- Buyer–seller messaging.
- Notifications and notification preferences.
- Activity and seller-performance dashboard.
- Supabase authentication and database integration.
- Initial AI provider abstraction and mock implementation.

### Incomplete or Not Yet Validated

- Checkout and payment processing.
- Full end-to-end verification of all user journeys.
- Complete account-deletion lifecycle, including permanent deletion of authentication identities and related records.
- Independent security audit and production hardening.
- Comprehensive student and seller verification.
- Fraud reporting, investigation and dispute-resolution workflows.
- Live AI assistant and autonomous agents.
- Evidence of sustained user adoption, transactions or revenue.

The distinction between implemented interface areas, working functionality and planned capabilities is important. The project remains under active development.

## 9. Security, Privacy and Trust

Security and trust are important product requirements because CampusPlug connects people who may not know one another.

The application includes authentication mechanisms and database Row Level Security policies intended to restrict access to user data.

However, the existence of these controls does not constitute an independent security audit or guarantee that the application is production-ready.

Areas requiring continued implementation and testing include:

- Authentication and protected routes.
- Server-side authorisation and database access policies.
- Validation of user input and uploaded files.
- Protection of environment variables and service credentials.
- Restricting conversations to authorised participants.
- Account deletion and data-retention behaviour.
- Student and seller verification.
- Fraud reporting and dispute handling.
- Future AI tool permissions, user-data separation, usage controls and auditability.

The project has not been independently security-audited.

Public portfolio materials must not expose real users' private messages, phone numbers, email addresses, credentials or other personal information.

## 10. Product Development Roadmap

The next development priorities are:

### Phase 1: Core Marketplace Completion
- Complete and test core marketplace user journeys.
- Improve listing management.
- Refine search and discovery.
- Improve buyer–seller communication.
- Resolve outstanding functionality issues.

### Phase 2: Trust and Safety
- Define a practical student and seller verification process.
- Improve account security.
- Develop fraud reporting and dispute-resolution procedures.
- Review account deletion and privacy controls.

### Phase 3: Transactions
- Evaluate appropriate checkout and payment options.
- Assess transaction-related risks.
- Introduce payment functionality only when the necessary operational and security requirements are satisfied.

### Phase 4: AI Integration
- Extend the existing AI-engine foundation.
- Evaluate useful AI features for buyers and sellers.
- Introduce live AI capabilities only where they provide clear user value.
- Establish appropriate permissions, privacy safeguards and usage controls.

### Phase 5: Market Validation and Expansion
- Test CampusPlug with UDS students.
- Gather user feedback.
- Measure marketplace activity and repeat usage.
- Refine the product based on evidence.
- Evaluate expansion to other Ghanaian universities only after meaningful validation.

## 11. What Success Would Mean

The immediate objective is not expansion for its own sake. It is to establish whether students at UDS find CampusPlug useful enough to browse listings, offer products and services, connect with buyers and return to the platform.

Useful validation indicators would include:

- Number of registered and active students.
- Number of active buyers and sellers.
- Number and quality of marketplace listings.
- Repeat usage and returning users.
- Successful buyer–seller connections.
- User feedback on usability and trust.
- Evidence of demand for promoted listings and other potential revenue models.

These are proposed validation indicators, not claims of existing traction.

The long-term ambition is to build a sustainable campus marketplace that can serve students across Ghanaian universities, provided the initial model demonstrates sufficient demand.

## 12. Closing

CampusPlug is an ongoing example of applying product thinking, collaborative AI-assisted software development and practical technology exploration to a real business problem.

The project began with the idea of improving how students discover products and services within their campus communities.

Through a sustained collaboration between its founder and ChatGPT as an AI software development partner, the concept has evolved into a working marketplace prototype with multiple application features and an emerging technical architecture.

The development journey demonstrates the potential of combining human product leadership, structured problem-solving and AI-assisted software engineering to turn an idea into a tangible digital product.

CampusPlug remains a work in progress. Product validation, completion of key workflows, security improvements and operational readiness remain important milestones before a wider launch.

**CampusPlug — Connecting Campus Communities Through a Dedicated Marketplace.**