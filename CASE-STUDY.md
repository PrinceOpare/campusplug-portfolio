# CampusPlug — Product Case Study

## 1. Project summary

CampusPlug is an early-stage campus marketplace designed to help students discover products, food, accommodation, services, and other student-relevant offers within their campus community.

The initial target market is students at the University for Development Studies (UDS) in Tamale, Ghana. The longer-term ambition is to validate the model at UDS and expand carefully to other Ghanaian universities if student demand supports it.

**Current status:** Active prototype and ongoing product development.

## 2. The problem

Students commonly use informal channels such as WhatsApp groups and personal networks to share items for sale and find services. These channels can make discovery difficult: product posts become mixed with unrelated conversations, information is scattered, and buyers may need to search through old messages or ask repeatedly for details.

CampusPlug explores whether a dedicated campus marketplace can make these offers easier to browse and organise in one place.

This is the product hypothesis being tested, not a claim that all students experience the problem in the same way. User validation and adoption testing remain important next steps.

## 3. Product concept and target users

CampusPlug brings campus-relevant listings into a searchable marketplace.

### Primary users

- **Student buyers:** browse listings, compare details, save items, and contact sellers.
- **Student sellers and service providers:** create listings with descriptions, prices, categories, images, and campus/location information.

### Product direction

The product is being developed around a mobile-friendly experience because students are likely to access campus services and listings on their phones. A desktop experience is also available.

## 4. Current product capabilities

The screenshots in this portfolio show interface work for:

- Marketplace homepage and category discovery.
- Search and listing browsing.
- Product detail pages with seller contact options.
- Seller listing creation forms.
- Saved items and shopping cart management.
- Account overview and profile settings.
- Buyer–seller messaging and notifications.
- Activity and seller-performance dashboard.

These are descriptions of screens and implemented interface areas. They should not be interpreted as evidence that every workflow has been fully tested at production scale.

## 5. Founder and product-lead contribution

The founder's role is best described as **Founder / Product Lead and AI-assisted product builder**.

Contribution areas include:

- Identifying the campus marketplace problem and defining the initial product direction.
- Choosing UDS as the initial validation environment.
- Defining user journeys and prioritising features.
- Making product and interface decisions.
- Using AI tools iteratively to support implementation, debugging, technical exploration, and documentation.
- Reviewing functionality and refining the product through repeated development cycles.
- Considering privacy, security, trust, and operational risks.

The product was not created through a single prompt. Development involved sustained, iterative collaboration with AI over multiple sessions. AI assistance contributed to code and technical work; the founder guided the product goals, decisions, review, and direction. This portfolio does not claim that the founder independently authored every line of code.

## 6. AI-assisted development approach

AI was used as a development partner across an extended build process, including:

1. Translating a business problem into product requirements.
2. Exploring user flows and interface behaviour.
3. Supporting implementation and troubleshooting.
4. Reviewing and refining features over repeated iterations.
5. Discussing architecture, data access, privacy, and security considerations.
6. Establishing an early reusable AI-engine foundation for future experimentation.

The project includes an initial AI abstraction with shared request/response types, a provider interface, a mock provider, and an engine function. This is a foundation for future integration—not a deployed autonomous agent or a live production AI service.

## 7. Technology and architecture

The current application stack includes:

- **Next.js** — application framework and routing.
- **React** — user interface.
- **TypeScript** — typed application code.
- **Tailwind CSS** — styling.
- **Supabase** — backend services and data/authentication capabilities.
- **OpenAI SDK package** — installed for future AI integration; a live model connection is not established by package installation alone.

The application is organised around the Next.js app structure, reusable interface components, and shared libraries. The AI foundation is separated into types, provider implementation, and an engine function so that providers can be changed or extended later.

## 8. Implemented areas versus unfinished work

### Present in the current prototype

- Marketplace browsing and category discovery.
- Search and listing presentation.
- Product detail interface.
- Seller listing form.
- Cart and saved-listing interface.
- Account and profile screens.
- Messaging and notifications interface.
- Activity/performance dashboard.
- Early AI provider abstraction and mock implementation.

### Not complete or not yet validated

- Checkout and payment processing.
- Full end-to-end verification of all user journeys.
- Complete account-deletion lifecycle, including permanent deletion of authentication identity and related records.
- Independent security audit and production hardening.
- Robust student/seller verification and fraud/dispute workflows.
- Live AI assistant or autonomous agents.
- Evidence of sustained user adoption, transactions, or revenue.

## 9. Security, privacy, and trust

Security and trust are important product requirements because the marketplace connects people who may not know one another.

Areas requiring continued implementation and testing include:

- Authentication and protected routes.
- Server-side authorisation and database access policies.
- Validation of user input and uploaded files.
- Protection of environment variables and service credentials.
- Restricting conversations to authorised participants.
- Account deletion and retention behaviour.
- Student/seller verification, fraud reporting, and dispute handling.
- Future AI tool permissions, tenant separation, usage controls, and auditability.

The project has not been independently security-audited. The portfolio screenshots and documentation must not expose real users' private messages, phone numbers, email addresses, credentials, or other personal data.

## 10. Roadmap

The next development priorities are:

1. Complete and test core marketplace user journeys.
2. Improve listing management and buyer–seller communication.
3. Define a safe and practical trust and verification process.
4. Evaluate checkout and payment options before implementing transactions.
5. Validate the product with real UDS students and measure whether it solves a meaningful problem.
6. Refine the AI foundation and only introduce AI features where they provide clear user value.
7. Use evidence from the UDS pilot to decide whether and how to expand.

## 11. What success would mean

The immediate objective is not expansion for its own sake. It is to establish whether students at UDS find CampusPlug useful enough to browse, list products, and return to the platform.

Useful validation signals would include active student buyers and sellers, quality listings, repeat usage, successful buyer–seller connections, and feedback on trust and usability.

## 12. Closing

CampusPlug is an example of applying AI-assisted development to a practical business problem: exploring how a focused digital marketplace could improve campus commerce.

The project demonstrates product thinking, iterative AI collaboration, practical technology exploration, and attention to the realities of building a trusted platform. It remains a work in progress, with validation, security review, and completion of key workflows still ahead.
