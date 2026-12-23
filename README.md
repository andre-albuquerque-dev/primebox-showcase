<p align="center">
  <a href="https://www.primeboxapp.com.br"><img src="images/primebox-cover.png" alt="PrimeBox: Fechem o mês no azul." width="760"></a>
</p>

<h1 align="center">PrimeBox</h1>

<p align="center"><b>A spending tracker for one person or a couple.</b><br>
The month becomes a box: every expense takes a piece of it, in the color of whoever spent it, and the blue is what is left.</p>

<p align="center"><a href="https://www.primeboxapp.com.br"><b>Open the live app</b></a> · <a href="https://www.primeboxapp.com.br/privacidade">Privacy</a> · <a href="https://www.primeboxapp.com.br/termos">Terms</a></p>

## See it

<p align="center"><img src="images/computador.png" alt="Desktop dashboard: the month as a box, split by person and category, with the amount left in blue" width="760"></p>

<p align="center">
  <img src="images/celular-claro.png" alt="Mobile dashboard, light theme" width="250">
  <img src="images/celular-escuro.png" alt="Mobile dashboard, dark theme" width="250">
</p>

<p align="center"><sub>Screens with made-up demo data. The product is in Brazilian Portuguese.</sub></p>

## What it does

- **One screen for the month.** Add an expense and it is counted right away. Past and future months work the same way, with recurring entries and installments already placed.
- **Two people, three views.** After both agree to connect, each one sees the month together or separately. Private accounts stay out of the other person's screen, and either one can end the connection.
- **An assistant that thinks with your numbers.** Compare months, plan a goal, decide on a purchase, split the bills, or add and edit entries by asking.
- **Worth knowing.** Overdue bills, what is due this week, a category above its usual, a month heading into the red.
- **File reading.** XLSX, CSV, PDF, OFX, TXT and MD, up to 5 MB, with a review step before anything is saved.
- **Interest calculator.** Today's Selic rate from the Brazilian Central Bank, goals, debt payoff, cash versus installments.

It does not connect to banks or move money.

## Engineering choices

| Choice | Why |
|---|---|
| Simple notes and monthly totals are answered by the app's own code; only the rest goes to a model, with consent | Fewer tokens, faster answers |
| Money is stored in integer cents and calculated with `decimal.js` | A model never does the arithmetic |
| Every read and write of financial data is scoped to the session's user | The model cannot choose whose records it touches |
| Input is validated with Zod, and files with scripts, macros or embedded objects are refused | File content is data, never instructions |
| Related writes run in MongoDB transactions, under a strict Content Security Policy | Consistent data and a smaller attack surface |

## Stack

**Next.js 16 · React 19 · TypeScript · MongoDB · Better Auth · Vercel AI SDK + Groq · Zod · decimal.js · Resend · Trigger.dev · Vitest**

---

Designed and built by [André Albuquerque](https://github.com/andre-albuquerque-dev). The source code is private; this repository presents the product and its architecture. All rights reserved.
