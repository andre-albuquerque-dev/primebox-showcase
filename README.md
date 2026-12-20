# PrimeBox

### A functional MVP for personal and shared expense management

PrimeBox brings monthly finances into one place: track expenses, plan upcoming payments, review imported transactions, and ask an AI assistant for help. Built for individuals and people managing finances together, it combines a practical financial workflow with careful AI engineering.

**[Explore PrimeBox](https://primeboxapp.com.br/)** · [Privacy](https://primeboxapp.com.br/privacidade) · [Terms](https://primeboxapp.com.br/termos)

![PrimeBox landing page showing its monthly financial calendar](images/primebox-landing.png)

## What PrimeBox does

- **Organizes your month:** track income, paid and upcoming expenses, installments, and recurring commitments in a calendar-based ledger.
- **Simplifies imports:** review transactions from supported CSV, XLSX, OFX, TXT, and text-based PDF files before confirming them.
- **Makes finance conversational:** ask the assistant to find transactions, create or update entries, or summarize your finances.
- **Supports shared finances:** connect with a partner and use individual or shared views based on consent and visibility settings.
- **Helps plan ahead:** explore upcoming commitments, registered investments, and compound-interest estimates.

## AI built around real financial tools

PrimeBox uses **Vercel AI SDK and Groq** to interpret requests, call server-side tools, and explain results. The assistant works with authenticated, scoped data and can search, create, update, and delete transactions through validated tools.

Specialized agent roles separate conversational assistance, import interpretation, behavioral insights, and financial analysis. The model handles language; deterministic TypeScript services and `decimal.js` calculate balances, totals, yields, and projections. This keeps financial arithmetic testable and independent of generated text.

## Responsible AI and token efficiency

- **On-demand inference:** opening the dashboard does not trigger an LLM call; the assistant responds to explicit user requests.
- **Controlled consumption:** bounded conversation history, output limits, and tool-loop limits constrain each request.
- **Concurrency-aware budgets:** an atomic database reservation protects the shared daily token budget when requests arrive simultaneously; usage and outcomes are recorded.
- **Less unnecessary inference:** local parsing and deterministic calculations handle suitable tasks, and multi-item actions can be grouped into bounded batches.
- **Visibility:** provider-call outcome and latency metrics support operational monitoring without recording prompts or financial content in metric tags.

AI calls require consent, a configured provider, and an enabled budget. Provider quotas and service configuration still apply.

## Security, privacy, and shared access

- **Session-scoped data:** financial repositories derive identity from the authenticated server session; the model cannot choose the user whose records it accesses.
- **Controlled sharing:** individual and joint views honor consent and configured visibility, with server-side authorization for sensitive operations.
- **Validated boundaries:** Zod schemas, rate limiting, upload validation, sanitization, and bounded inputs protect application and assistant workflows.
- **Concurrent operations:** database constraints and transactions protect critical state changes; atomic reservations coordinate the AI budget across requests.
- **Privacy by design:** provider requests minimize context and sanitize detectable identifiers, while consent and revocation are handled server-side.

## AI-assisted engineering

Project-specific **agent skills** guide development across MongoDB isolation, token FinOps, privacy, Brazilian financial calculations, reconciliation, TypeScript, and human approval checkpoints. These skills are used in the development workflow; they are not presented as dynamic features of the end-user assistant.

The data layer also includes a user-scoped MongoDB Atlas vector-search path as a foundation for retrieval-augmented generation. It requires index provisioning and is not presented as an active production RAG feature. The application currently uses server-side AI SDK tools rather than exposing financial data through an MCP server.

## Technology

**Next.js App Router · TypeScript · MongoDB/Mongoose · Better Auth · Vercel AI SDK · Groq · Zod · decimal.js · Vitest · Trigger.dev**

Background processing depends on service configuration and deployment. PrimeBox does not automatically connect to bank accounts or promise investment returns.

---

Designed and built by [André Albuquerque](https://github.com/andre-albuquerque-dev). The application source code is private; this repository presents the product and its architecture.
