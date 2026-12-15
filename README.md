# Construction ERP: From Drawing to Final Account

Contractors price jobs in Excel, buy in another tool and pay staff in a third. This ERP carries a job in one system from the first drawing to the final account.

**Status:** all planned modules built and tested on sample projects (the screenshots show test data). The Windows installer is verified under Wine and awaiting its first real-PC install.

## Screenshots

![Estimate](screenshots/3-construction-estimate.png)
![3D quantities](screenshots/3-construction-3d.png)

## What it does

- Takeoff from PDF and CAD drawings; quantities from 3D IFC/BIM models
- Bill of quantities, rate library, markups, tender PDF and Excel export
- Tendering, budgets, purchasing, stores, subcontracts, site diaries and RFIs
- Client billing, schedule with 4D/5D views, HR and payroll, finance ledger, documents
- AI assistant, including voice notes transcribed on the machine

## Architecture

```mermaid
flowchart LR
  E[Electron desktop app] --> W[Next.js / React front end]
  W --> API[.NET 10 API<br/>EF Core]
  API --> PG[(PostgreSQL 18)]
  API --> BK[Daily backups<br/>one-click restore]
```

- Maker-checker approvals; posted documents are immutable; every save is versioned
- Windows installer bundles its own database; also runs as a server with Docker

---

This repository is a showcase: it holds the description, screenshots and architecture only. The source code is private. Code walkthroughs are available on request.

Built by Aman G. ([github.com/amanuel727](https://github.com/amanuel727)), Serk Group, Mekelle, Ethiopia.
