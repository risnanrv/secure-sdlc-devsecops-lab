# Phase 2 Threat Model Data Flow Diagram

This diagram is a source-backed Data Flow Diagram (DFD). External entities are rectangles, processes are rounded rectangles, data stores are cylinders, and subgraphs show major trust zones. Dashed flows represent integrations found in source/configuration whose runtime availability was not verified.

Unless a path begins with `reference/juice-shop/`, source paths are relative to `reference/juice-shop/`.

```mermaid
flowchart TB
  User["External user"]
  Browser["Browser + Angular SPA\ncomponents, services, route guards"]
  BrowserData[("Browser storage\nlocal/session storage, cookie")]
  Google["Google user-info service"]
  LLM["OpenAI-compatible LLM provider"]
  Web3["Web3 wallet/provider ecosystem"]
  Operator["Operator / monitoring consumer"]

  subgraph TB1["Trust zone: user-controlled browser"]
    User -->|"navigation, forms, files"| Browser
    BrowserData -->|"token, email, basket ID"| Browser
  end

  subgraph TB2["Trust zone: Juice Shop Node.js process"]
    Express(["Express server\nparsers, middleware, routes"])
    Auth(["Authentication and authorization\nJWT, roles, authenticatedUsers"])
    REST(["Generated REST resources\n/api/* via finale-rest"])
    Custom(["Custom business handlers\n/rest/*, profile, upload, B2B"])
    Socket(["Socket.IO server"])
    Chat(["Chat handler + server-side tools"])
    Static(["Static SPA/files and Angular fallback"])

    Express --> Auth
    Auth --> REST
    Auth --> Custom
    Express --> REST
    Express --> Custom
    Express --> Socket
    Custom --> Chat
    Express --> Static
  end

  subgraph TB3["Trust zone: application data stores"]
    SQLite[("SQLite via Sequelize\nusers, cards, baskets, wallet, etc.")]
    Mars[("MarsDB\norders and reviews")]
    Files[("Filesystem\nuploads, FTP PDFs, logs, keys, assets")]
  end

  Browser -->|"HTTP: /api, /rest, uploads, bearer token/cookie"| Express
  Browser <-->|"Socket.IO events"| Socket
  Express -->|"SPA/static responses"| Browser
  REST <--> SQLite
  Custom <--> SQLite
  Custom <--> Mars
  Custom <--> Files
  Chat <--> SQLite
  Chat <--> Mars
  Chat -.->|"messages, tool results, API key"| LLM
  Browser -.->|"OAuth user-info request"| Google
  Browser -.->|"wallet-related UI traffic"| Web3
  Custom -.->|"/rest/web3/*"| Web3
  Express -->|"logs and /metrics"| Operator
```

## Evidence

- Browser bootstrap, route guards, and HTTP service patterns: `frontend/src/main.ts`, `frontend/src/app/app.routing.ts`, `frontend/src/app/Services/`.
- Server route registration, static serving and Socket.IO startup: `server.ts`.
- JWT/authentication: `lib/insecurity.ts`, `routes/login.ts`, `routes/2fa.ts`, `routes/passkey.ts`.
- Persistence: `models/index.ts`, `data/mongodb.ts`.
- Filesystem, LLM, Google and Web3: `routes/fileUpload.ts`, `routes/order.ts`, `routes/chat.ts`, `frontend/src/app/Services/user.service.ts`, and `/rest/web3/*` registrations in `server.ts`.
