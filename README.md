<p align="center">
  <img src="assets/logo.svg" width="140" alt="Fusoul Arbaa Plus logo"/>
</p>

<h1 align="center">Fusoul Arbaa Plus</h1>

<p align="center">
  <b>Offline ERP &amp; accounting system for a concrete-block factory — production, payroll, automatic pricing and an Arabic AI assistant</b><br/>
  نظام حسابات وإدارة لمعمل بلوك: إنتاج، عمال، تسعير تلقائي، ومساعد ذكي بيشتغل بدون إنترنت
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white"/>
  <img src="https://img.shields.io/badge/.NET_6-512BD4?style=for-the-badge&logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/WinForms-0078D6?style=for-the-badge&logo=windows&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white"/>
  <img src="https://img.shields.io/badge/OneDrive_Excel_Sync-0078D4?style=for-the-badge&logo=microsoftexcel&logoColor=white"/>
  <img src="https://img.shields.io/badge/Works_Offline-2E7D32?style=for-the-badge"/>
</p>

> 🔒 **This is a project showcase.** Fusoul Arbaa Plus is commercial software built for a real client, so the source code is kept private. A live demo can be shown on request.

---

## 📌 Overview

Fusoul Arbaa Plus is a Windows desktop ERP built for a real concrete-block factory in Syria. Beyond standard accounting, it models how the factory actually works: **raw materials → production recipes → finished blocks**, workers paid **per block, weekly or monthly**, and block prices that **update automatically** when the cost of sand or cement changes.

The *Plus* edition adds an **offline AI assistant** that understands everyday Syrian Arabic, answers from the factory's data and records operations only after the owner confirms.

**~10,900 lines of C#** · custom dark theme and brand identity · shipped as a single self-contained `.exe`.

---

## 📸 Screenshots

> Screens below use demo data.

<p align="center"><b>Dashboard — profit breakdown, pending approvals and how many blocks current materials can produce</b><br/><img src="https://raw.githubusercontent.com/mohamad-alshatter/mohamad-alshatter/main/screenshots/fusoul-dashboard.png" alt="Dashboard"/></p>

| Workers &amp; payroll | AI assistant — production entry awaiting confirmation |
|---|---|
| <img src="https://raw.githubusercontent.com/mohamad-alshatter/mohamad-alshatter/main/screenshots/fusoul-workers.png" alt="Workers"/> | <img src="https://raw.githubusercontent.com/mohamad-alshatter/mohamad-alshatter/main/screenshots/fusoul-assistant.png" alt="AI assistant"/> |

---

## ✨ Features

| Module | What it does |
|---|---|
| 🏭 **Production** | Records production runs, consumes raw materials using each block type's recipe, adds finished blocks to stock and calculates worker wages |
| 👷 **Workers &amp; payroll** | Per-block, fixed weekly or monthly pay · payments &amp; advances · account statements · productivity · printable weekly payroll ("pay-day" view) |
| 💰 **Automatic block pricing** | Cost = materials (latest purchase price) + labour + electricity + water + profit margin. A pricier purchase of sand or cement re-prices every block type and shows exactly what changed |
| 📦 **Material coverage** | Dashboard table showing how many blocks the current stock can produce for each type and which material runs out first — colour-coded red / orange / green |
| ✅ **Pending approvals** | Workers can record sales and purchases; the manager approves or deletes them (optional PIN) |
| 🧾 **Invoices** | Sales, purchases and sales returns for blocks, cement and any other item · discounts · credit · printing |
| 💵 **Cash, expenses &amp; parties** | Cash boxes, expenses, customers and suppliers with full statements |
| 📊 **Reports** | Daily report, profit, sales, expenses, debts and more |
| ☁️ **OneDrive Excel sync** | A password-protected, read-only Excel file on OneDrive updates automatically so the owner can follow the numbers from home |
| 💬 **WhatsApp price list** | Sends the current block &amp; material price list (USD and SYP) to any customer in one click |

---

## 🤖 Offline Arabic AI assistant (F1)

Talk to it like you would talk to your accountant — in Syrian Arabic:

- **Production:** *"How much did we produce today?"* · *"We poured 1,500 blocks of size 15"* → records production, consumes materials and splits per-block wages
- **Materials:** *"Are the materials enough for 3,000 blocks?"*
- **Pricing:** *"What does a size-15 block cost us and how much do we make on it?"* · *"Why did block prices go up?"*
- **Workers:** *"How much do we owe the workers this week?"* · *"I gave Khaled $30"* · *"Advance of 200,000 SYP to Samer"*
- **Accounts:** sales, profit, cash, debts, expenses, receipts &amp; payments, drafting sales invoices
- **Purchase invoices from PDF or photos**, read offline and prepared for entry

Built on custom rule-based Arabic NLP and fuzzy matching against the factory's own data — **no internet and no heavy AI model**. Nothing is saved until the user presses **Confirm**. An automated self-test runs a list of real phrases against demo data to catch regressions.

---

## 🛠️ Tech stack &amp; architecture

- **Language / framework:** C#, .NET 6, Windows Forms (UI built in code, HiDPI-aware for 100% / 125% / 150% scaling)
- **Database:** SQLite (Microsoft.Data.Sqlite)
- **Integrations:** OneDrive Excel export · WhatsApp · PdfPig for PDF invoices
- **Delivery:** self-contained single-file `.exe` with one-click install and desktop shortcut

```
Program.cs              Entry point
Data/Db.cs              Database connection, schema, settings, backup
Data/Accounting.cs      Invoices, stock, cash and balances logic
Data/Factory.cs         Production, recipes, workers, payroll and pricing
Assistant/              Arabic NLP, assistant engine, invoice reader, self-test
UI/                     All screens (built in code)
```

---

<p align="center">
  Built by <a href="https://github.com/mohamad-alshatter"><b>Mohamad Alshatter</b></a> ·
  📫 <a href="mailto:mohamadalshatter182@gmail.com">mohamadalshatter182@gmail.com</a>
</p>
