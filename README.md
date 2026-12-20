# PrimeBox

### A live personal-finance product built with AI agents—and deterministic finance.

**[Open PrimeBox](https://primeboxapp.com.br/)** · [Privacy](https://primeboxapp.com.br/privacidade) · [Terms](https://primeboxapp.com.br/termos) · [Public project page](https://github.com/andre-albuquerque-dev/primebox-showcase)

PrimeBox is a deployed web application for managing a monthly financial ledger, reviewing upcoming expenses, importing transactions, and planning together with a trusted partner. It is a real product—not a chatbot mockup: the assistant can search the authenticated user's ledger and execute scoped create, update, and delete tools.

> **Source code is private.** This public repository is a product and engineering case study; it does not contain the application source or development history.

## The technical interview

### “Where does AI actually help—and what does it not control?”

The model interprets natural-language requests and explains results. It does **not** calculate balances, expense totals, investment yields, or cash-flow projections. Those values come from deterministic TypeScript finance engines using decimal arithmetic. The AI calls server-side tools for authorized data and actions; it cannot choose a `userId` or query another user's records.

The application uses the Vercel AI SDK with Groq as its configured model provider. A request requires explicit user consent, a configured model, and a positive token budget. There is no default model or silent provider fallback.

### “Is this one general-purpose agent?”

The AI is divided by task rather than asked to do everything:

- **Financial chat agent:** interprets a request and calls Zod-validated tools for ledger search, transaction writes, summaries, investments, and authorized shared views.
- **Behavioral CFO agent:** turns deterministic facts and projections into bounded, structured explanations and suggestions; it is instructed not to recalculate or promise returns.
- **Import interpretation:** file parsers handle supported structured formats locally where possible; optional AI classification helps interpret supported text and document inputs. Every import has a review step before it can be committed.
- **Deterministic analysis agents:** analyze cash flow, recurring expenses, installments, and highlights in code—not by asking the language model to do financial arithmetic.
- **Background jobs:** Trigger.dev workers support import processing and cached insights when that service is configured and deployed.

This separation keeps language generation useful while preserving a testable source of truth for financial results.

### “What did you do to keep AI usage efficient and bounded?”

- The dashboard loads without invoking an LLM; model calls happen only after an explicit user action.
- Request history, prompt sizes, output tokens, and tool-loop steps are bounded.
- The server reserves a shared daily token budget atomically before a provider call, then records actual usage or a failed/unknown outcome. Setting `MAX_DAILY_TOKENS=0` disables calls by default.
- Multi-item writes use bounded batches; known calculations, parsing, and validation stay local.
- Provider calls record low-cardinality outcome and latency metrics, not prompts, financial content, email addresses, or user IDs.

The budget complements, but does not replace, the provider's own rate and spending limits.

### “Where are RAG and MCP in the architecture?”

**RAG:** the data layer defines a 768-dimension MongoDB Atlas vector-search path that scopes knowledge retrieval to the authenticated user. Atlas index provisioning is required, and this retrieval path is not represented as an active production assistant feature. The shipped chat flow primarily uses explicit, scoped financial tools; this distinction avoids claiming that a configured schema equals a deployed RAG system.

**MCP:** PrimeBox does not currently expose an MCP server or connect external MCP clients to financial data. The in-app assistant uses server-side AI SDK tools instead. That is a deliberate security boundary: adding MCP would require the same session-derived identity, consent, per-user scope, validation, and write safeguards—not a shortcut around them.

### “How do concurrent requests and shared accounts stay isolated?”

- Each financial repository is constructed from the authenticated server session; callers and model-generated arguments cannot select another user's identity.
- MongoDB queries, vector retrieval, imports, and shared views enforce user scope in the repository layer.
- Shared access follows explicit, versioned consent and configured visibility. Sensitive writes use server-side authorization; transactions and database constraints protect critical state changes.
- Token reservations use an atomic database update, so simultaneous requests cannot each spend the same remaining daily budget.
- Input schemas, unambiguous record matching, idempotency checks, rate limits, and bounded request sizes protect write and import boundaries.

Privacy is part of the design: the app asks for AI consent, sanitizes detectable identifiers before provider calls, minimizes the context sent, and keeps financial data out of public AI controls. These controls are not a claim of legal certification; operational security and provider terms still need review.

### “How did you guide AI-assisted development?”

The repository includes focused, project-specific agent skills under `.github/skills/`. They give coding agents concrete guardrails for MongoDB scope isolation, token budgets, LGPD/privacy review, Brazilian financial calculations, transaction reconciliation, TypeScript, and human approval checkpoints. These are development instructions for agents—not end-user skills or a claim that the financial assistant dynamically loads skills.

## Product capabilities

- Monthly ledger for paid, scheduled, recurring, and installment transactions.
- Review-first imports for supported CSV, XLSX, OFX, TXT, and text-based PDF inputs; no OCR.
- Individual and consent-based shared financial views.
- Transaction tools through the assistant, plus deterministic cash-flow and investment calculations.
- Responsive web app with authenticated account and profile flows.

PrimeBox does not automatically connect to bank accounts and does not promise financial returns. External services and background processing depend on their deployment configuration.

## Stack

**Next.js App Router · TypeScript · MongoDB/Mongoose · Better Auth · Vercel AI SDK · Groq · Zod · decimal.js · Vitest · Trigger.dev**

## About the project

Designed and built by [André Albuquerque](https://github.com/andre-albuquerque-dev), SDET & QA Lead. PrimeBox demonstrates product engineering across AI orchestration, deterministic financial logic, secure data boundaries, privacy-aware provider use, and testable TypeScript services.

The application source remains private; this public page describes the architecture without exposing code, secrets, or customer data.
