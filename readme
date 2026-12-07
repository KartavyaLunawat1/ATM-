<div align="center">

# 🏧 ATM Simulation

**A simple and interactive ATM banking system built in C**

*PIN authentication · Balance inquiry · Deposits · Withdrawals · Secure access*

![Language](https://img.shields.io/badge/language-C-2B4A9A?style=for-the-badge&logo=c&logoColor=white)
![Type](https://img.shields.io/badge/app-console%20menu-E2874F?style=for-the-badge)
![Project](https://img.shields.io/badge/project-ATM%20Simulation-22303F?style=for-the-badge)
![Event](https://img.shields.io/badge/C%20Mini%20Hackathon-UPES-2B4A9A?style=for-the-badge)

**ATM Simulation Project**

</div>

---

## 📌 The problem

Traditional banking operations require users to perform several basic transactions such as checking their balance, depositing money and withdrawing cash.

The goal of this project is to simulate these **essential ATM operations** through a simple console-based C program while also providing basic security through **PIN authentication**.

---

## ✅ Our solution

A menu-driven **ATM Simulation System** that authenticates the user and allows common banking operations from a single console interface.

| | |
|-|-|
|🔐 **PIN Authentication**|User must enter the correct PIN before accessing the ATM|
|🛡️ **3 Attempts**|Access is blocked after three incorrect PIN attempts|
|💰 **Balance Inquiry**|Displays the current account balance|
|📥 **Deposit**|Adds a valid amount to the existing balance|
|📤 **Withdrawal**|Withdraws money while checking available funds|
|⚠️ **Validation**|Invalid amounts and insufficient balance are handled|
|🔄 **Menu Loop**|ATM remains active until the user chooses Exit|

---

## 🧭 How it works

```mermaid
flowchart TD
    A([START]) --> B[Welcome to ATM]
    B --> C[Enter PIN]
    C --> D{PIN correct?}

    D -- No --> E[Increase failed attempts]
    E --> F{3 attempts reached?}
    F -- No --> C
    F -- Yes --> G[Card Blocked]
    G --> Z([END])

    D -- Yes --> H[ATM Main Menu]

    H --> I[1 Check Balance]
    H --> J[2 Deposit Money]
    H --> K[3 Withdraw Money]
    H --> L[4 Exit]

    I --> M[Display Current Balance]
    M --> H

    J --> N[Enter Deposit Amount]
    N --> O{Amount valid?}
    O -- Yes --> P[Add Amount to Balance]
    O -- No --> Q[Show Invalid Amount]
    P --> H
    Q --> H

    K --> R[Enter Withdrawal Amount]
    R --> S{Amount valid?}
    S -- No --> T[Show Invalid Amount]
    S -- Yes --> U{Enough Balance?}
    U -- No --> V[Insufficient Balance]
    U -- Yes --> W[Deduct Amount]
    W --> X[Dispense Cash]
    T --> H
    V --> H
    X --> H

    L --> Z
```

---

## 🔐 Authentication

The ATM begins by asking the user to enter a PIN.

```text
===== WELCOME TO ATM =====

Enter your PIN: 1234
PIN correct!
```

The user gets a maximum of **3 attempts**.

```text
Wrong PIN!
Attempts left: 2

Wrong PIN!
Attempts left: 1

Wrong PIN!
Card Blocked!
```

This prevents unlimited authentication attempts.

---

## 🖥️ ATM Menu

After successful authentication, the user gets access to the main ATM menu.

```text
=--= ATM MENU =--=

1. Check Balance
2. Deposit Money
3. Withdraw Money
4. Exit

Enter your choice:
```

The menu continues running until **Exit** is selected.

---

## 💰 Banking operations

### 1️⃣ Check Balance

Displays the amount currently available in the account.

```text
Your balance is Rs 5000.00
```

---

### 2️⃣ Deposit Money

The user enters the amount they want to deposit.

```text
Enter amount to deposit: 1500

Money deposited successfully!
New balance: Rs 6500.00
```

### Balance calculation

```c
balance = balance + deposit;
```

Invalid deposit amounts are rejected.

---

### 3️⃣ Withdraw Money

The program first verifies that the requested amount is valid and that sufficient balance is available.

```text
Enter amount to withdraw: 2000

Please collect your cash.
Remaining balance: Rs 4500.00
```

### Balance calculation

```c
balance = balance - withdraw;
```

If the requested amount exceeds the available balance:

```text
Insufficient balance!
```

---

## 🔑 Default account configuration

The current program uses predefined values for demonstration purposes.

|Setting|Value|
|-|-:|
|**ATM PIN**|`1234`|
|**Initial Balance**|`Rs. 5000.00`|
|**Maximum PIN Attempts**|`3`|

> The PIN and balance are hard-coded because this project is designed as an educational ATM simulation rather than a real banking application.

---

## 🎫 Sample transaction

```text
==================================
          ATM SIMULATION
==================================

Enter your PIN: 1234

PIN correct!

----------- ATM MENU -------------
1. Check Balance
2. Deposit Money
3. Withdraw Money
4. Exit
----------------------------------

Enter your choice: 2

Enter amount to deposit: 2000

Money deposited successfully!
New balance: Rs 7000.00

----------- ATM MENU -------------
1. Check Balance
2. Deposit Money
3. Withdraw Money
4. Exit
----------------------------------

Enter your choice: 3

Enter amount to withdraw: 1500

Please collect your cash.
Remaining balance: Rs 5500.00
```

---

## 🗂️ Repository files

|File|Purpose|
|-|-|
|`Atm.c`|Complete source code for the ATM simulation|
|`ATM_Simulation_Mini_Hackathon pdf.pdf`|Project documentation / mini hackathon report|
|`README.md`|Project overview, documentation and instructions|

### Program structure

The program performs the following major operations:

|Section|Responsibility|
|-|-|
|**PIN Verification**|Authenticates the user before providing ATM access|
|**Menu Loop**|Repeatedly displays available banking operations|
|**Balance Inquiry**|Displays the available account balance|
|**Deposit Logic**|Validates and adds money to the balance|
|**Withdrawal Logic**|Checks funds and deducts the requested amount|
|**Exit**|Safely terminates the ATM session|

---

## 🧠 C concepts used

This project demonstrates several fundamental C programming concepts:

`Variables` · `Data Types` · `printf()` · `scanf()` · `if-else` · `for loop` · `do-while loop` · `switch-case` · `break` · `Arithmetic Operators` · `Relational Operators` · `Input Validation`

---

## 🚀 Getting started

### 1. Clone the repository

```bash
git clone https://github.com/KartavyaLunawat1/ATM-.git
```

### 2. Open the project folder

```bash
cd ATM-
```

### 3. Compile

Using **GCC**:

```bash
gcc Atm.c -o atm
```

### 4. Run

**Windows**

```bash
atm.exe
```

**Linux / macOS**

```bash
./atm
```

---

## ⚠️ Edge cases handled

- Incorrect PIN entries are detected
- Maximum of three PIN attempts are allowed
- Invalid ATM menu choices are handled
- Negative or invalid deposit amounts are rejected
- Negative or invalid withdrawal amounts are rejected
- Withdrawal beyond the available balance is prevented
- Balance is updated after every successful transaction
- ATM menu continues until the user selects Exit

---

## 🎯 Learning outcomes

Through this project, we learned how to:

- Build a menu-driven application in C
- Implement basic authentication logic
- Work with conditional statements
- Use `switch-case` effectively
- Implement `for` and `do-while` loops
- Validate user input
- Perform and track basic banking calculations
- Convert a real-world problem into program logic

---

## 🔭 What's next

- [ ] Multiple bank accounts
- [ ] Change PIN functionality
- [ ] Transaction history
- [ ] Mini statement generation
- [ ] Fund transfer between accounts
- [ ] File handling for permanent account data
- [ ] Daily withdrawal limits
- [ ] Receipt generation
- [ ] Hidden PIN input
- [ ] Improved input validation
- [ ] GUI version of the ATM
- [ ] Database integration

---

## ⚠️ Disclaimer

This project is an **educational ATM simulation** created to demonstrate fundamental C programming concepts.

It does not connect to a real bank, process real financial transactions, or implement production-level banking security.

---

<div align="center">

### 🏧 Simple Banking. Built with C.

Made for the **C Programming Mini Hackathon · UPES**

[![GitHub](https://img.shields.io/badge/GitHub-KartavyaLunawat1-181717?style=for-the-badge&logo=github)](https://github.com/KartavyaLunawat1)

⭐ **If you like this project, consider giving the repository a star!**

</div>
