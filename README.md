# Nathan Tionardi

**Business analyst in Melbourne with a technical background.** I work out what people need behind what they ask for, then turn it into requirements that can be built.

At Singkep Putra Perkasa, I worked with the heads of operations and finance to map their reporting process and write the user stories. Six feature requests turned out to be two real needs, which I met with simpler changes that shipped faster. My Computer Science (Data Science) degree from Monash University means I can also query the data, trace a wrong number to its source and build a working version.

**Open to work** · [Portfolio](https://nathan-tionardi.onrender.com) · [Email](mailto:nathantionardi@gmail.com)

## Featured projects

### [dq-sentinel](https://github.com/NathanATT/dq-sentinel) &nbsp;[![CI](https://github.com/NathanATT/dq-sentinel/actions/workflows/ci.yml/badge.svg)](https://github.com/NathanATT/dq-sentinel/actions/workflows/ci.yml)

A data quality monitor for a daily pipeline. When a dashboard number moves, it traces the lineage back to the likeliest cause and writes a short report a manager can act on.

- Caught all 24 planted data incidents with no false failures, and blamed none of the 4 real business changes on the data
- On a harder stress set, ranked the right cause first for 27 of 32 incidents that moved a metric

`Python` `DuckDB` `SQL` `Pydantic`

### [recon-engine](https://github.com/NathanATT/recon-engine) &nbsp;[![CI](https://github.com/NathanATT/recon-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/NathanATT/recon-engine/actions/workflows/ci.yml)

Matches a store's sales ledger against its card processor's settlement file. Every exception carries a reason code, and anything uncertain goes to a person instead of being guessed.

- Reconciled 10,398 records without auto-clearing a single planted issue or wrong match, and held that on a messier stress set

`PostgreSQL` `SQL` `Python` `Docker`

### [cv-evidence](https://github.com/NathanATT/cv-evidence) &nbsp;[![CI](https://github.com/NathanATT/cv-evidence/actions/workflows/ci.yml/badge.svg)](https://github.com/NathanATT/cv-evidence/actions/workflows/ci.yml)

Turns CVs in English or Indonesian, including phone scans, into structured JSON. Every value links to the exact text it came from.

- 97% accuracy on core identity fields for text PDFs and 73% for scans, using rules and local OCR with no paid API

`TypeScript` `Node.js` `Hono` `Tesseract` `Zod`

### [RecipeLogger](https://github.com/NathanATT/RecipeLogger) &nbsp;·&nbsp; [Live demo](https://recipelogger.vercel.app)

Works out what a recipe really costs from ingredient purchases, then suggests a selling price. Built for a local bakery, where it cut recipe entry from 15 minutes to 30 seconds.

`React` `TypeScript` `Node.js` `Express` `MongoDB`

<sub>Results for the first three projects come from synthetic datasets. Each repo includes the full evaluation and its limitations.</sub>

### Also built

- **Application Status Tracker** ([case study in my portfolio](https://nathan-tionardi.onrender.com)): process maps, user stories and a trade-offs register behind an automation that cut manual logging by about 95%
- **[MarkItDown for Mac](https://github.com/NathanATT/MarkItDownApp)**: a native SwiftUI app for Microsoft's MarkItDown file converter
- **[Eggio](https://eggio-demo.onrender.com)**: a financial planning demo with projections and PDF export, running entirely in the browser

## Skills

| | |
|:--|:--|
| **Business analysis** | Requirements elicitation, process mapping, gap analysis, user stories and acceptance criteria, UAT |
| **Data and reporting** | SQL, Excel (Power Query, pivots), Tableau, data quality, root cause analysis |
| **Delivery** | Agile/Scrum, Jira, technical documentation |
| **Technical** | Python, TypeScript, React, Node.js, PostgreSQL, MongoDB, REST APIs, Git |
