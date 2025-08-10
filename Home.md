
# Project Technical Documentation

## Overview
This project handles banking operations such as account transfers and withdrawals, supporting both checking and savings accounts. It uses **CQRS with MediatR**, repositories for data access, and includes receipt generation.

---

## Architecture
- **Language:** C#
- **Framework:** .NET
- **Pattern:** CQRS with MediatR
- **Persistence:** Repository Pattern
- ** Architecture:** Clean architecture



- **Entities:**
  - `CheckingAccount`
  - `SavingsAccount`
  - `Transaction`
  - `Receipt`

---

## Features
- **Transfer** between accounts, including currency exchange handling.
- **Withdraw** from checking or savings accounts with overdraft checks.
- Automatic **receipt** creation for transactions.
- Currency conversion via `ICurrencyExchangeRepository`.

---

## Commands & Handlers

### `TransferCommandHandler`
Handles transfers between accounts.

**Key steps:**
1. Validate accounts exist.
2. Check transfer amount is > 0.
3. Handle currency conversion if needed.
4. Check balances and overdraft limits.
5. Update both accounts.
6. Record transaction.
7. Generate receipt.

**Repositories used:**
- `IAccountRepository`
- `ITransactionRepository`
- `IReceiptRepository`
- `ICurrencyExchangeRepository`

---

### `WithdrawCommandHandler`
Handles withdrawals from accounts.

**Key steps:**
1. Validate account exists.
2. Check withdrawal amount is > 0.
3. Check balance/overdraft limits.
4. Update account balance.
5. Record transaction.
6. Generate receipt.

**Repositories used:**
- `IAccountRepository`
- `ITransactionRepository`
- `IReceiptRepository`

---

## Validation
FluentValidation can be applied to ensure:
- Positive amounts.
- Accounts exist before processing.
- Currency codes are valid.
- Transfer and withdraw limits are respected.

---

## Unit Testing
Recommended framework: **xUnit**

### Steps to Set Up:
1. Install xUnit:
   ```bash
   dotnet add <YourTestProject> package xunit
   dotnet add <YourTestProject> package xunit.runner.visualstudio
   dotnet add <YourTestProject> package Moq
