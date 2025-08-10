
# Project Technical Documentation

## Overview
This project handles banking operations such as account transfers and withdrawals, supporting both checking and savings accounts. It uses **CQRS with MediatR**, repositories for data access, and includes receipt generation.

---

## Architecture
- **Language:** C#
- **Framework:** .NET
- **Pattern:** CQRS with MediatR
- **Persistence:** Repository Pattern
- **Architecture:** Clean architecture
<img width="1011" height="556" alt="Screenshot 2025-08-10 105502" src="https://github.com/user-attachments/assets/4958788a-7c2e-4c97-aa30-7f471667dadc" />




- **Entities:**
  - `Account`
  - `CheckingAccount`
  - `SavingsAccount`
  - `Transaction`
  - `Receipt`
  - `CurrencyExchangeRate`
  - ` AuditLog`
  - ` APPUser`
---
## Authentication & Authorization

### Overview
This project implements **JWT (JSON Web Token)** authentication to secure API endpoints and manage user sessions.  
It also includes **role-based authorization** with two predefined roles:
- **User** 
- **Admin** 

### 1. User Registration and Login
**Endpoint:** 
<img width="1549" height="171" alt="Screenshot 2025-08-10 111603" src="https://github.com/user-attachments/assets/f5b3f5b4-e92f-46a2-9bb5-317a81473ac1" />


**Description:**  
**Request Body Example:**
json

{
  "email": "habiba@example.com",
  "password": "strongPass123?",
  "phoneNumber": "+20116754321",
  "username": "habiba",
  "role": "user"
}

---

## Features
- **Transfer** between accounts, including currency exchange handling.
- **Withdraw** from checking or savings accounts with overdraft checks.
- **Deposit** balance into account.
- Automatic **receipt** creation for transactions.
- Auditlog for user interaction including the action and entity affected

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
- `IAuditLogRepository`
- ` IAuthRepository`
- `ITransactionRepository`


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

---

## Validation
FluentValidation applied to ensure:
- Positive amounts.
- Accounts exist before processing.
- Currency codes are valid.


---

## Unit Testing
Recommended framework: **xUnit**

### Steps to Set Up:
1. Install xUnit:
   ```bash
   dotnet add <YourTestProject> package xunit
   dotnet add <YourTestProject> package xunit.runner.visualstudio
   dotnet add <YourTestProject> package Moq
