CampusPlug – System Architecture



CampusPlug is a student-focused marketplace initially designed for the University for Development Studies (UDS).



The application uses Next.js and React for its web interface, while Supabase provides authentication and PostgreSQL database services.



The architecture separates the user interface, application-level request handling and backend data services.



Core Components



\- \*\*Frontend:\*\* Next.js 16, React 19 and TypeScript.

\- \*\*Authentication:\*\* Supabase Auth with session management.

\- \*\*Backend:\*\* Next.js server-side routes and authentication callbacks.

\- \*\*Database:\*\* Supabase PostgreSQL.

\- \*\*Access control:\*\* PostgreSQL Row Level Security policies.

\- \*\*Marketplace:\*\* Product listings, search and shopping cart.

\- \*\*Communication:\*\* Student messaging and notifications.

\- \*\*Account management:\*\* Profiles and account settings.



The diagram represents the current prototype architecture. Some planned capabilities, including live AI integration and payment processing, are not yet implemented.





\## System Architecture Diagram



```mermaid

flowchart TD

&#x20;   U\["UDS Students<br/>Buyers and Sellers"]



&#x20;   subgraph FRONTEND\["CampusPlug Frontend"]

&#x20;       UI\["Next.js 16 / React 19"]

&#x20;       MARKET\["Marketplace<br/>Listings, Search and Cart"]

&#x20;       COMM\["Messaging and Notifications"]

&#x20;       PROFILE\["Profiles and Account Settings"]

&#x20;   end



&#x20;   subgraph BACKEND\["Application Backend"]

&#x20;       PROXY\["Authentication Proxy"]

&#x20;       ROUTES\["Next.js Server Routes"]

&#x20;       CALLBACK\["Authentication Callbacks"]

&#x20;   end



&#x20;   subgraph SUPABASE\["Supabase Services"]

&#x20;       AUTH\["Supabase Authentication"]

&#x20;       DB\[("PostgreSQL Database")]

&#x20;       RLS\["Row Level Security"]

&#x20;   end



&#x20;   U --> UI

&#x20;   UI --> MARKET

&#x20;   UI --> COMM

&#x20;   UI --> PROFILE

&#x20;   UI --> PROXY

&#x20;   PROXY --> AUTH

&#x20;   ROUTES --> AUTH

&#x20;   CALLBACK --> AUTH

&#x20;   MARKET --> DB

&#x20;   COMM --> DB

&#x20;   PROFILE --> DB

&#x20;   ROUTES --> DB

&#x20;   DB --> RLS

```

**Implementation status:** This diagram illustrates the current CampusPlug prototype architecture. Live AI integration and payment processing are planned capabilities and have not yet been implemented.

