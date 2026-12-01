# ◈ Banking Management System

<p align="center">   \<img src="assets/banner.png" alt="BANKING-MANAGEMENT Banner" width="100%"> \</p>

<p align="center">   A Python-based command-line banking application for managing accounts, transactions, and balances. </p>

<p align="center">   \<a href="[https://github.com/ISBANDURAHUMAN-R/Banking-Management-System/actions/workflows/ci.yml](https://github.com/ISBANDURAHUMAN-R/Banking-Management-System/actions/workflows/ci.yml)">     \<img src="[https://github.com/ISBANDURAHUMAN-R/Banking-Management-System/actions/workflows/ci.yml/badge.svg](https://github.com/ISBANDURAHUMAN-R/Banking-Management-System/actions/workflows/ci.yml/badge.svg)" alt="CI">   </a> </p>

---

## ✴︎ About

Banking Management System is a command-line financial management application developed using Python. It provides essential banking operations such as account creation, deposits, withdrawals, balance inquiries, and transaction history management with persistent CSV storage.

## ❖ Key Features

- Create bank accounts with unique account numbers.
- Deposit money with amount validation.
- Withdraw funds with balance and overdraft checks.
- Check account balances.
- Maintain transaction history.
- Store account information in `accounts.csv`.
- Record financial transactions in `transactions.csv`.
- Navigate banking operations through a menu-driven terminal interface.

## ➴ System Architecture

```mermaid
flowchart TD
    A["Terminal User Interface"] --> B["Menu Selection"]

    B --> C["Create Account"]
    B --> D["Deposit Funds"]
    B --> E["Withdraw Funds"]
    B --> F["Check Balance"]
    B --> G["Transaction History"]

    C --> H["Account Validator"]
    D --> I["Deposit Validator"]
    E --> J{"Sufficient Balance?"}
    F --> K["Account Lookup"]
    G --> L["Transaction Lookup"]

    J -->|Yes| M["Update Account Balance"]
    J -->|No| N["Insufficient Funds Alert"]

    H --> O[("accounts.csv")]
    I --> M
    M --> O
    M --> P[("transactions.csv")]
    K --> O
    L --> P
```

## ⬢ Technologies Used

- Python 3
- CSV — Persistent account and transaction storage
- OS — File handling
- Datetime — Transaction timestamps

## ⟡ Requirements

- Python 3.8 or higher

## ▲ Installation

```bash
git clone https://github.com/ISBANDURAHUMAN-R/Banking-Management-System.git
cd Banking-Management-System
python main.py
```

## ※ Developer

**Created, Developed & Owned by Isbandu Rahuman R**

GitHub: [ISBANDURAHUMAN-R](https://github.com/ISBANDURAHUMAN-R)

A Python-based banking application for account management and transaction tracking.
