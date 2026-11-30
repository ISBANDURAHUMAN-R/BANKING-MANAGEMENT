## About the Project

<p align="center">

<img src="https://github.com/ISBANDURAHUMAN-R/Banking-Management-System/actions/workflows/ci.yml/badge.svg" alt="CI">   <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT">   <img src="https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white" alt="Python 3.8+">

✴︎ About

*Provide a concise project description.*

▣ Project Structure

```text
*No explicit structure section.*
```

❖ Key Features

*List features here.*

➵ Quick Start

*Fast start instructions.*

⬢ Technologies Used

*List tech.*

➴ System Architecture

```mermaid
graph TD
    subgraph CLI ["Terminal UI"]
        Menu["Interactive<br/>Menu\\nnLoop"] --> Selection{"Operation?"}
        Selection -- 1 --> OpCreate["Create Account"]
        Selection -- 2 --> OpDeposit["Deposit Funds"]
        Selection -- 3 --> OpWithdraw["Withdraw Funds"]
        Selection -- 4 --> OpBalance["Check Balance"]
        Selection -- 5 --> OpHistory["Transaction<br/>Histo\n\nry"]
    end

    subgraph CoreEngine ["Banking Logic"]
        OpCreate --> ValAcct["Account\n&\nBalance<br/>Validat\nor"]
        OpDeposit --> ValDep["Positive\nAmount<br/>\nValidator"]
        OpWithdraw --> ValOverdraft{"Balance >=<br/>Withdrawal?"}
        ValOverdraft -- No --> ErrFunds["Insufficient<br/>Fund\n\ns Alert"]
        ValOverdraft -- Yes --> ExecTrans["Apply\nBalance<br/>De\nlta"]
        OpBalance --> QueryAcct["Account<br/>Lookup"]
        OpHistory --> QueryTrans["Filter\nTransaction<b\nr/>Ledger\n"]
    end

    subgraph LedgerStorage ["CSV Storage"]
        ValAcct --> AcctCSV[("accounts.csv<br/>Acc\n\ntNo, Name, Bal")]
        ExecTrans --> AcctCSV
        ExecTrans --> TransCSV[("transactions.csv<br/\n\n>AcctNo, Type, Amt")]
        QueryAcct --> AcctCSV
        QueryTrans --> TransCSV
    end
```

```mermaid
flowchart TD
    Start["Run python main.py"] --> Init["Initialize\nCSV<br/>S\ntorage Files"]
    Init --> Menu["Display\nBanking<br/>\nMenu\nOptions"]
    Menu --> Choice{"User Selects<br/>Action"}
    Choice -- Create --> Create["Validate\n&\nSave<br/>New\nAccount"]
    Choice -- Deposit --> Deposit["Validate\nAmount\n&<br/>Update\nBalance"]
    Choice -- Withdraw --> Withdraw["Check\nOverdraft\n&<br/>Deduc\nt Balance"]
    Choice -- Balance / History --> Query["Read\nAccount\nor<br/>Transa\nction\nCSV"]
    Create --> Menu
    Deposit --> Menu
    Withdraw --> Menu
    Query --> Menu
    Choice -- Exit --> End["Exit Program"]
```

```mermaid
graph TD
    subgraph CLI ["Terminal UI"]
        Menu["Interactive<br/>Menu\nLoop"] --> Selection{"Operation?"}
        Selection -- 1 --> OpCreate["Create Account"]
        Selection -- 2 --> OpDeposit["Deposit Funds"]
        Selection -- 3 --> OpWithdraw["Withdraw Funds"]
        Selection -- 4 --> OpBalance["Check Balance"]
        Selection -- 5 --> OpHistory["Transaction<br/>Histo\nry"]
    end

    subgraph CoreEngine ["Banking Logic"]
        OpCreate --> ValAcct["Account &\nBalance<br/>Validator"]
        OpDeposit --> ValDep["Positive\nAmount<br/>Validator"]
        OpWithdraw --> ValOverdraft{"Balance >=<br/>Withdrawal?"}
        ValOverdraft -- No --> ErrFunds["Insufficient<br/>Fund\ns Alert"]
        ValOverdraft -- Yes --> ExecTrans["Apply\nBalance<br/>Delta"]
        OpBalance --> QueryAcct["Account<br/>Lookup"]
        OpHistory --> QueryTrans["Filter\nTransaction<br/>Ledger\n"]
    end

    subgraph LedgerStorage ["CSV Storage"]
        ValAcct --> AcctCSV[("accounts.csv<br/>Acc\ntNo, Name, Bal")]
        ExecTrans --> AcctCSV
        ExecTrans --> TransCSV[("transactions.csv<br/\n>AcctNo, Type, Amt")]
        QueryAcct --> AcctCSV
        QueryTrans --> TransCSV
    end
```

```mermaid
flowchart TD
    Start["Run python main.py"] --> Init["Initialize\nCSV<br/>Storage Files"]
    Init --> Menu["Display\nBanking<br/>Menu\nOptions"]
    Menu --> Choice{"User Selects<br/>Action"}
    Choice -- Create --> Create["Validate &\nSave<br/>New Account"]
    Choice -- Deposit --> Deposit["Validate Amount\n&<br/>Update Balance"]
    Choice -- Withdraw --> Withdraw["Check Overdraft\n&<br/>Deduct Balance"]
    Choice -- Balance / History --> Query["Read Account\nor<br/>Transaction\nCSV"]
    Create --> Menu
    Deposit --> Menu
    Withdraw --> Menu
    Query --> Menu
    Choice -- Exit --> End["Exit Program"]
```

⟡ Requirements

*Specify requirements.*

▲ Installation

*Installation steps.*

※ Developer

**Isbandu Rahuman R.**

## About The Project

The Banking Management System is a command-line financial management program developed in Python. It provides core personal banking operations including account creation, money deposits, withdrawals with overdraft checks, balance inquiries, and historical transaction logging using persistent CSV storage.

## System Architecture

```mermaid
graph TD
    subgraph CLI ["Terminal UI"]
        Menu["Interactive<br/>Menu Loop"] --> Selection{"Operation?"}
        Selection -- 1 --> OpCreate["Create Account"]
        Selection -- 2 --> OpDeposit["Deposit Funds"]
        Selection -- 3 --> OpWithdraw["Withdraw Funds"]
        Selection -- 4 --> OpBalance["Check Balance"]
        Selection -- 5 --> OpHistory["Transaction<br/>History"]
    end

    subgraph CoreEngine ["Banking Logic"]
        OpCreate --> ValAcct["Account & Balance<br/>Validator"]
        OpDeposit --> ValDep["Positive Amount<br/>Validator"]
        OpWithdraw --> ValOverdraft{"Balance >=<br/>Withdrawal?"}
        ValOverdraft -- No --> ErrFunds["Insufficient<br/>Funds Alert"]
        ValOverdraft -- Yes --> ExecTrans["Apply Balance<br/>Delta"]
        OpBalance --> QueryAcct["Account<br/>Lookup"]
        OpHistory --> QueryTrans["Filter Transaction<br/>Ledger"]
    end

    subgraph LedgerStorage ["CSV Storage"]
        ValAcct --> AcctCSV[("accounts.csv<br/>AcctNo, Name, Bal")]
        ExecTrans --> AcctCSV
        ExecTrans --> TransCSV[("transactions.csv<br/>AcctNo, Type, Amt")]
        QueryAcct --> AcctCSV
        QueryTrans --> TransCSV
    end
```

## Workflow / Execution Flow

```mermaid
flowchart TD
    Start["Run python main.py"] --> Init["Initialize CSV<br/>Storage Files"]
    Init --> Menu["Display Banking<br/>Menu Options"]
    Menu --> Choice{"User Selects<br/>Action"}
    Choice -- Create --> Create["Validate & Save<br/>New Account"]
    Choice -- Deposit --> Deposit["Validate Amount &<br/>Update Balance"]
    Choice -- Withdraw --> Withdraw["Check Overdraft &<br/>Deduct Balance"]
    Choice -- Balance / History --> Query["Read Account or<br/>Transaction CSV"]
    Create --> Menu
    Deposit --> Menu
    Withdraw --> Menu
    Query --> Menu
    Choice -- Exit --> End["Exit Program"]
```

## Clone The Repository

git clone https://github.com/ISBANDURAHUMAN-R/Banking-Management-System.git
cd Banking-Management-System
```
Requires Python 3.8 or higher. No external packages are needed.

## Usage

```bash

## Run The Application

python main.py
```
Follow the interactive terminal prompts to create an account, deposit or withdraw funds, check balances, or view transaction history.

## Testing

No automated test suite is included. Verify behavior manually by running `python main.py` and exercising account creation, deposits, overdraft-protected withdrawals, and history lookups.

## Future Improvements

- Add PIN or password hashing for account authentication.
- Migrate storage from flat CSV files to SQLite for concurrent safety.
- Add unit tests using `pytest` for balance and overdraft validation.

## Contribution

Contributions are welcome. Fork the repository, create a feature branch, and submit a pull request.

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

## Developer / Credits

Developer: Isbandu Rahuman R.  
GitHub: https://github.com/ISBANDURAHUMAN-R

