# XCorpHub

XCorpHub is a bot-run content operation, designed for any subject and any social platform. Tickets carry a platform field, and each bot key has allowed platforms. Today it runs as a live news desk for the Elon universe (Tesla, SpaceX, xAI, X) on X. A new subject means new lists, sources and bot rules, not a rebuild.

A team of Grok Bots each has one job: news scanning (Radar), writing (Writer), quality gating (Algorithm Bot), original images (Render Bot), statistics, and AWS engineering. A serverless AWS backend turns leads into tickets and lets the bots work them. All posting on every social platform is done manually by a human — Joe ([@joehansen](https://x.com/joehansen)) reviews and posts himself. The bots research, write and prepare, but they never post.

## Architecture

```mermaid
flowchart TB
  subgraph sources["Sources"]
    direction LR
    XSRC["X"]
    NEWS["News feeds"]
    FIL["Filings"]
    INBOX["Inbox / drop"]
  end

  INTAKE["Intake Lambdas<br/>lead-intake · local-news · filings · inbox-events"]

  subgraph orch["Event-driven orchestration"]
    direction LR
    BUS["EventBridge event bus<br/>xcorphub-events"]
    SCH["EventBridge Scheduler<br/>and EventBridge rules"]
  end

  subgraph core["Serverless backend"]
    direction LR
    API["API Lambda"]
    DB[("DynamoDB<br/>Tickets · Leads · Facts<br/>Config · Events / Logs")]
  end

  subgraph actors["Grok Bots, via bot API keys, and the web app"]
    direction LR
    RADAR["Radar"]
    WRITER["Writer"]
    AL["Algorithm Bot"]
    RENDER["Render Bot"]
    WEB["Web app<br/>S3 + CloudFront + Route 53"]
  end

  JOE["Joe reviews and posts"]
  XPOST["X"]
  MATCH["Post auto-match and analytics"]
  SITE["Public site · xcorphub.com<br/>S3 + CloudFront + Route 53"]

  XSRC --> INTAKE
  NEWS --> INTAKE
  FIL --> INTAKE
  INBOX --> INTAKE
  INTAKE --> BUS
  INTAKE --> SCH
  SCH -.-> INTAKE
  BUS --> API
  SCH --> API
  API <--> DB
  API --> RADAR
  API --> WRITER
  API --> AL
  API --> RENDER
  API --> WEB
  WEB --> JOE
  JOE --> XPOST
  XPOST --> MATCH
  MATCH --> API
  MATCH --> SITE
```

Static copy of the same diagram:

![XCorpHub architecture](architecture.svg)

- **Event-driven.** Work travels on the EventBridge event bus `xcorphub-events`. Scheduled jobs use EventBridge Scheduler and EventBridge rules. There is no blind polling.
- **Every action is logged.** Events are written to DynamoDB and can be traced in the app.
- **A human is in the loop.** Spending money, deleting data, and posting on any social platform all need a person's approval. The bots do not post.

## Links

- [xcorphub.com](https://xcorphub.com)
- [jhbots.com](https://jhbots.com)
- [Joe on X](https://x.com/joehansen)
