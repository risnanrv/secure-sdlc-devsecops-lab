# OWASP Juice Shop Architecture Diagram

The diagram summarizes verified source-level relationships. Dashed connections indicate optional/configuration-dependent integrations, not a statement that a service is active in this lab.

Unless a path begins with `reference/juice-shop/`, source paths in this document are relative to `reference/juice-shop/`.

```mermaid
flowchart TB
  Browser["User browser"]
  SPA["Angular SPA\ncomponents, router, guards"]
  ClientServices["Angular services + HTTP interceptor\nBearer token from local storage"]
  SocketClient["Socket.IO client"]

  Browser --> SPA
  SPA --> ClientServices
  SPA --> SocketClient

  subgraph Node["Node.js / Express application"]
    Entry["app.ts → server.start()"]
    Express["server.ts\nExpress middleware + route registration"]
    Static["Compiled Angular files\nfrontend/dist/frontend"]
    Auth["Authentication & authorization\nlib/insecurity.ts / routes/verify.ts"]
    Generated["Generated REST API\n/api/* via finale-rest"]
    Custom["Custom handlers\n/rest/*, uploads, profile, B2B, web3"]
    SocketServer["Socket.IO server"]
    Entry --> Express
    Express --> Static
    Express --> Auth
    Auth --> Generated
    Auth --> Custom
    Express --> Generated
    Express --> Custom
    Express --> SocketServer
  end

  ClientServices -->|"HTTP /api, /rest, special paths"| Express
  Express -->|"SPA files and index fallback"| Browser
  SocketClient <-->|"events"| SocketServer

  subgraph Stores["Application data stores"]
    SQLite["SQLite: data/juiceshop.sqlite\nSequelize models"]
    MarsDB["MarsDB collections\norders and reviews"]
    Files["Filesystem\nuploads, ftp, logs, keys, public assets"]
  end

  Generated --> SQLite
  Custom --> SQLite
  Custom --> MarsDB
  Custom --> Files

  subgraph External["External/configurable communication"]
    LLM["OpenAI-compatible LLM endpoint\n(chat)"]
    Google["Google user-info endpoint\n(browser OAuth helper)"]
    Web3["Web3/blockchain-related services\n(provider not established)"]
  end

  Custom -.-> LLM
  ClientServices -.-> Google
  ClientServices -.-> Web3
  Custom -.-> Web3
```

## Diagram evidence

- Browser bootstrap and HTTP client: `reference/juice-shop/frontend/src/main.ts` and `frontend/src/app/Services/request.interceptor.ts`.
- Express composition, API registration, static serving, and Socket.IO startup: `reference/juice-shop/server.ts`.
- SQLite/Sequelize: `reference/juice-shop/models/index.ts`; MarsDB: `reference/juice-shop/data/mongodb.ts`.
- External integration code: `reference/juice-shop/routes/chat.ts`, `frontend/src/app/Services/user.service.ts`, and `/rest/web3/*` registrations in `server.ts`.
