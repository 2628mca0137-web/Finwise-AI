# FinWise AI

An AI-powered personal finance management and advisory platform built with the **MERN Stack** (MongoDB, Express.js, React.js, Node.js) and **Google Gemini AI**. FinWise AI helps users track income and expenses, manage budgets, set financial goals, simulate financial plans, and interact with a safeguarded, context-aware AI financial assistant.

**Project Guide:** Mr. Sunder  
**Team Runtime Terror:** Saksham Yadav (Team Lead), Saksham Varshney, Sarvagya Bhardwaj, Shorya Varshney, Sarthak Giri

---

## Features

- **Authentication & Security:** Secure signup, login, and profile management with `bcryptjs` password hashing, JWT authentication, and protected API routes via `authMiddleware.js`.
- **Dashboard & Analytics:** Live overview cards, monthly summaries, spending insights, recent transactions, and interactive bar/pie charts powered by Recharts.
- **Transactions Management:** Full CRUD operations for income and expenses with search, filtering, and a category ledger view.
- **Budgets & Financial Goals:** Track monthly spending limits against expenses, set target goals, and record contributions with automatic progress calculation.
- **Financial Plans & Simulation:** Create, duplicate, compare, and simulate financial scenarios using projection math in `simulationService.js`.
- **Safeguarded AI Financial Assistant:** Powered by the Google Gemini API (server-side only) with:
  - **Domain Restriction (`financeDomainService.js`):** Filters out non-finance queries so the assistant stays strictly focused on personal finance.
  - **Context Injection (`financialContextService.js`):** Summarizes the user's actual MongoDB records to provide personalized advice.
  - **Confirmation-Based Actions (`pendingActionService.js`):** AI-proposed database changes (e.g., adding an expense) are saved as `PendingAction` records and require explicit user confirmation before execution.
- **Reports & Settings:** Dynamic financial reporting (`reportCalculations.js`) and user preferences stored via `SettingsContext.jsx`.

---

## System Architecture

```text
[ USER BROWSER ]
       |
       v
[ REACT FRONTEND (Vite + Tailwind CSS + Recharts + Lucide Icons) ]
  Pages, Components, Contexts (AuthContext, FinanceContext, PlansContext)
  HTTP Requests via Axios (apiClient.js) + JWT Bearer Token Header
       |
       v
[ NODE.JS + EXPRESS.JS BACKEND (server.js -> app.js) ]
  Middleware: CORS, JSON Parser, authMiddleware.js, errorHandler.js
  Routes: /api/auth, /api/transactions, /api/budgets, /api/goals, /api/plans, /api/ai
       |
       +--------------------------+--------------------------+
       |                          |                          |
       v                          v                          v
[ MONGOOSE ODM ]       [ DOMAIN & AI SERVICES ]     [ SIMULATION SERVICE ]
  User, Transaction,     financeDomainService.js      simulationService.js
  Budget, FinancialGoal, financialContextService.js   (Plan Projections)
  FinancialPlan,         pendingActionService.js
  ChatHistory,           geminiService.js
  PendingAction                  |
       |                         v
       v               [ GOOGLE GEMINI AI API ]
[ MONGODB ATLAS ]      (Server-side API Key)
