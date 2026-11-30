# Case study: Tom

**I find the problem, decide what to build, and build it with AI.**

A case study of one product I took from market research to the App Store on my own.

> **Tom** is an AI travel insurance app for Brazilians going abroad, sold through travel agencies.
> Status: in App Store review · public launch planned for January 2027.

📄 [Download the PDF version](tom-case-study.pdf)

<p align="center"><img src="img/en-home.jpg" alt="Tom app home screen" width="280"></p>

| 14 | 40 | 4 | 1 |
|:-:|:-:|:-:|:-:|
| competitors and substitutes mapped | buyer profiles tested against two pitches | products built: iOS app, API, agency portal, back-office | AI agent on Claude, with guardrails |

---

## 1 · Discovery

### People buy travel insurance they don't understand

Insurance talks like a contract. People sign first and read the fine print when something goes wrong.

| $193M | +13.1% | ~30% |
|:-:|:-:|:-:|
| Travel insurance premiums in Brazil, 2024 | Growth over 2023 | Share of Brazilian travelers who bought insurance (2022) |

<sub>Source: SUSEP data via CNSEG, as cited by HelloSafe. USD at R$5 = US$1.</sub>

### What customers complain about

- **Claims denied or paid late.** The theme that repeats across every major brand I reviewed.
- **Fine print found too late.** Coverage turns out different from what the traveler expected.
- **Refunds on cancellation.** Hard to get money back when a trip changes.

> **Key insight**
> Travelers who book with an agency buy whatever insurance the agency suggests, without comparing. The agency is where the decision happens.

### How I researched it

- **14** competitors and substitutes: prices, channels, agency commissions
- **4** leading brands' public complaints, read one by one
- **40** buyer profiles across income and buying habits, tested on two pitches
- **1** unit economics model: margin, break-even, sensitivity

---

## 2 · Strategy

### The product decisions, and why

**Channel: sell through travel agencies, not straight to consumers.**
The agency already owns the moment of purchase. I tested an app-only pitch against an agency-led pitch.

| Pitch | Result |
|---|---|
| App on its own | 2 of 40 buy |
| Agency suggests Tom | 7 of 40 buy |
| Agency bookers only | 0 → 6 of 11 |

**Experience: show what is covered, and what is not, before the price.**
Tom resells insurers' policies at the insurer's price, so it can't win on price. It competes on clarity and on help with claims, the gap every complaint pointed to.

**Interface: quote through a chat with an AI agent.**
A short conversation replaces a long form. The agent pulls prices and coverage only from the insurer's data, so it can't invent a number.

**Trust: health data stays on the phone and never changes the price.**
Travelers can carry allergies and medications for a doctor abroad without fearing a higher premium. Refunds within 7 days, before the trip.

**Launch: test with agencies before opening to the public.**
Pilot with 50 agencies: the goal is 10 sign-ups and 3 letters of intent. Four launch gates come first, including a legal opinion, after the regulator suspended a large insurer's travel line in 2026.

### Unit economics

| $17 | ~$3 | 23/day |
|:-:|:-:|:-:|
| Median price, 7 days in Europe, across competitors | Projected contribution per policy | Policies to break even. Card installment fees could cut margin by 70%. |

---

## 3 · Product

### What I built

| Quote by chatting with the AI agent | See what's covered before paying | Health history for a doctor abroad, in English |
|:-:|:-:|:-:|
| <img src="img/en-agent-start.jpg" alt="Chat with the AI agent" width="240"> | <img src="img/en-plans.jpg" alt="Coverage before price" width="240"> | <img src="img/en-qr.jpg" alt="Health summary QR code for a doctor" width="240"> |

<sub>Screenshots use demo data.</sub>

### Process

**Discovery** (market, complaints, regulation) → **Strategy** (agency channel, pitch tests) → **UX** (chat quote, coverage first) → **AI agent** (prompt, tools, guardrails) → **Build** (iOS, API, portal, back-office) → **Launch** (App Store, gates, pilot)

### AI guardrails I designed

- Prices and coverage only from the insurer
- The agent never confirms a payment
- No medical advice: routes to a doctor
- Says it is an AI and stays on topic

---

**Tom is in App Store review. Public launch planned for January 2027.**

Also built: **Sidemed**, an AI healthcare app for travelers, live on the App Store with users in 17+ countries.

Built with Claude Code · [Jean Menezes on LinkedIn](https://www.linkedin.com/in/jean-magalhaes/)
