# WeSum

**Group financial ledger, automated dues collection, and micro-lending platform.**

[![Get it on Google Play](https://img.shields.io/badge/Download_WeSum-Google_Play-00C853?style=for-the-badge&logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=com.swapnilsalunke.wesum)  
**Live App:** [Download WeSum on Google Play](https://play.google.com/store/apps/details?id=com.swapnilsalunke.wesum)

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat&logo=postgresql&logoColor=white)
![Status](https://img.shields.io/badge/Source-Private%20%2F%20Proprietary-lightgrey?style=flat)

> **Note:** The source code for WeSum is hosted in a private repository to protect production IP and financial logic. This repository serves as the public engineering showcase, system architecture documentation, and product walkthrough. Recruiters and engineers can reach out for a live code review or architecture demo.

---

## Overview

WeSum replaces messy spreadsheets, manual cash registers, and fragmented WhatsApp tracking for Housing Societies, Self-Help Groups (SHGs), startup teams, and community funds. It embeds a strict double-entry accounting engine directly inside a social, chat-first mobile interface.

## System Architecture

```mermaid
flowchart LR
    subgraph Client ["Client Layer"]
        App["Flutter App<br/>(Riverpod • Realtime)"]
    end

    subgraph Core ["Core Ledger & Data (Supabase)"]
        Auth["Auth & RLS"]
        DB[("PostgreSQL<br/>Double-Entry Ledger")]
        Triggers["ACID Triggers<br/>(Balance Reconciliation)"]
        Auth --> DB
        DB --> Triggers
    end

    subgraph Services ["Payments & Governance"]
        Cashfree["Cashfree Gateway<br/>(Checkout & Splits)"]
        FastAPI["FastAPI Engine<br/>(Webhooks & Midnight Cron)"]
        Cashfree -->|Webhooks| FastAPI
    end

    App <-->|Streams & Queries| Auth
    App -->|Online Pay| Cashfree
    FastAPI -->|Penalties, Dues & Settlement| DB
```
*Note: High-level architectural representation for overview purposes; internal security layers, edge cases, and database internals are omitted.*

### Core Engineering Highlights

1. **Strict Double-Entry Immutable Ledger**
   * Financial rows are never mutated or deleted to clear debts.
   * Every event is appended chronologically as a `CREDIT` (settled incoming cash or online payments) or `DEBIT` (penalties, charges, or loan obligations).
   * Unpaid penalties act as Accounts Receivable rather than cash deductions, keeping the group's real liquidity isolated from pending member debts.

2. **Database-Level ACID Triggers**
   * PostgreSQL triggers (`process_transaction_balances`, `on_initiative_transaction`) automatically reconcile group `cash_balance`, `bank_balance`, and campaign `collected_amount` on every settled transaction.
   * Row Level Security (RLS) enforces strict tenant isolation across `OWNER`, `ADMIN`, and `MEMBER` roles.

3. **Automated Governance (Cron Engine)**
   * Scheduled backend jobs run at midnight to generate recurring monthly dues (`process_monthly_dues`), accrue daily loan interest (`process_loan_interest`), and apply late fees (`process_late_penalties`).
   * Smart expiry logic automatically closes flexible fundraisers at deadline while keeping mandatory `FIXED_DUES` campaigns active in an overdue state so members can settle late fees.

4. **Dynamic Checkout & Offline Cash Reconciliation**
   * **Online:** Cashfree SDK integration dynamically computes each member's true target (Base Share + Accumulated Penalties), enforces a penalty floor, and handles partial balance settlements.
   * **Offline:** Admins can log physical cash handoffs (`is_cash = true`) directly into the ledger, triggering the same balance reconciliation pipeline.

---

## Product Capabilities

* **4 Campaign Modes:** Fixed Dues (mandatory recurring bills), Equal Split, Flexible Goal, and Open Fund, with optional 100% strict target caps.
* **Chat-Integrated Finance:** Live `InitiativeBubble` cards inside group chats displaying real-time progress bars, status badges (`Due Today`, `LATE`, `PAID`), and pinned admin announcements.
* **Micro-Loans & Trust Score:** Tracks group-issued loans, active loan liabilities, automated interest calculation, and member reliability scores.
* **Real-Time Contributor Breakdown:** Separates settled contributions from unpaid late fees per member with live completion tracking.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Mobile Client** | Flutter, Dart, Riverpod, Flutter Secure Storage |
| **Backend & Automation** | Python, FastAPI, Uvicorn, Scheduled Cron Jobs |
| **Database & Auth** | Supabase (PostgreSQL, Row Level Security, Realtime, Triggers) |
| **Payments** | Cashfree SDK (Online Checkout & Vendor Split APIs) |

---

## Preview

| Group Chat & Initiative Bubble | Real-Time Contributor Ledger | Smart Checkout & Penalties |
| :---: | :---: | :---: |
| ![Chat Bubble](assets/screenshots/chat_bubbles.png) | ![Ledger Sheet](assets/screenshots/grp_statement.png) | ![Checkout](assets/screenshots/pay_screen.png) |

---

## Contact

Built by **Swapnil Salunke**.  
If you would like to test the app, discuss the ledger architecture, or schedule a technical walkthrough of the private codebase, connect on [LinkedIn](https://www.linkedin.com/in/swapnil-salunke-63729b1b8) or email `swapnilsalunke2003@gmail.com`.
