# "Bill Splitting" project

A project for CS690

- [Deployment Guide](Deployment)
- [User Guide](User-Guide)
- [Development Guide](Development)
- [Latest Release](https://github.com/adamhuston/CS690-Project-BillSplitting/releases/)

## 0.1 - Scenario

"A day in the life of Jamie"

**Morning**

Jamie grabs a coffee and looks at the receipt from last night’s dinner with friends. They promised to split the bill, but Jamie ended up paying for everyone. “I need to remind them to send me their share,” Jamie mutters, folding the receipt into a wallet already cluttered with others.

**Late Morning**

At work, Jamie gets a text from a roommate: “Hey, did you pay the internet bill? I’ll send you my share later.” Jamie thinks about it and realizes they already paid last week. They reply, “Yeah, I did. But don’t forget you still owe me for groceries too.”

The roommate sends a thumbs-up emoji. Jamie sighs, thinking about how often they forget who owes what.

**Lunch**

During lunch, Jamie scrolls through a group chat with their friends. Someone asks, “Who paid for the concert tickets again? Was it Jamie?” Another friend chimes in: “I think I sent you the money already, right?”

Jamie opens their banking app to check and quickly loses track of all the transactions. “There has to be an easier way to keep this straight,” Jamie thinks.

**Afternoon**

After work, Jamie stops by the store to grab snacks for the apartment. While waiting in line, they wonder if their roommate will actually pay them back this time. “I always end up covering more than I should,” Jamie mutters.

**Evening**

Back home, Jamie tries to reconcile the bills for the apartment. There’s a stack of receipts, random Venmo payments, and unanswered texts. Frustrated, Jamie decides to call it a night, thinking, “I need a better way to track this stuff.”

## 0.2 -  Business Requirement

What the system must achieve to deliver value.

- **BR1**: Jamie needs a tool that can track shared debts and payments to reduce time spent reconciling shared expenses.
     - **Success Criteria**: The system shall reduce time spent managing personal debts by 50%

## 0.3 - Use Cases
**Definitions**
- *Debt*: A financial obligation owed to the user
- *Payment*: A financial transaction that reduces one or more debts
- *Bill*: A shared expense that generates debts among participants

### **UC1**: Record a debt

**Primary Actor**: User

**Trigger**: User wants to document that someone owes them money

**UC1 Functional Requirements**
- ✅[UC1-FR1](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/1) - The system shall allow the user to create a debt (High)
- ✅[UC1-FR2](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/2) - A debt shall have a debtor (High)
- ✅[UC1-FR3](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/3) - A debt shall include a creditor (default is the user) (Medium)
- ✅[UC1-FR4](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/4) - A debt shall have an amount greater than 0 (High)
- ✅[UC1-FR5](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/5) - A debt shall include a date (Medium)
- ✅[UC1-FR6](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/6) - A debt shall include a unique ID (Medium)
- ✅[UC1-FR7](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/7) - A debt may include a human-readable description (Low)

### **UC2**: Record a Payment

**Primary Actor**: User

**Trigger**: User receives a payment

**UC2 Functional Requirements**
- ✅[UC2-FR1](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/8) - The user shall record a payment with the system (High)
- ✅[UC2-FR2](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/9) - A payment shall be linked to one or more debts (High)
- ✅[UC2-FR3](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/10) - A payment shall have an amount greater than 0 (High)
- ✅[UC2-FR4](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/11) - A payment shall have a date (Medium)
- ✅[UC2-FR5](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/12) - The system shall update the remaining balance of the linked debts (High)
- ✅[UC2-FR6](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/13) - The system shall mark a debt as "Settled" when fully paid (Low)
- ✅[UC2-FR7](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/14) - The system shall allow partial payments towards a debt (Medium)

### **UC3**: Record a bill

**Primary Actor**: User

**Trigger**: User pays a shared expense

**UC3 Functional Requirements**
- ✅[UC3-FR1](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/15) - The system shall allow the user to create a bill (Medium)
- ✅[UC3-FR2](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/16) - A bill shall include a total amount greater than 0 (Medium)
- ✅[UC3-FR3](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/17) - A bill shall include a date (Medium)
- ✅[UC3-FR4](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/18) - A bill shall include a unique ID (Medium)
- ✅[UC3-FR5](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/19) - A bill shall include one or more participants (Medium)
- ✅[UC3-FR6](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/20) - The system shall calculate each participant's share (Medium)
- ✅[UC3-FR7](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/21) - The system shall generate corresponding debts for each participant (Medium)

### **UC4**: View summaries of transactions

**Primary Actor**: User

**Trigger**: User wants to review outstanding balances or transaction history.

**UC4 Functional Requirements**
- ✅[UC4-FR1](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/22) - The system shall display all outstanding debts (High)
- ✅[UC4-FR2](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/23) - The system shall display the total amount owed to the user (Medium)
- ⏭️[UC4-FR3](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/24) - The system shall display total amount the user owes others (Deferred)
- ✅[UC4-FR4](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/25) - The system shall allow filtering by person (Medium)
- ✅[UC4-FR5](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/26) - The system shall display transaction history (High)

### Non-functional Requirements

- ✅[NFR1](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/27) - The system shall persist data between sessions (High)
- ✅[NFR2](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/28) - The system shall load data in under 2 seconds (Low)
- ✅[NFR3](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/29) - The system shall prevent invalid numeric input (Medium)
- ✅[NFR4](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/30) - The system shall handle up to 1,000 transactions (Low)
- ✅[NFR5](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/31) - The system shall ensure unique IDs (High)

## 0.4 - Constraints

- The UI will be console-based
- Dotnet latest version

## 0.5 - Prototype

A basic prototype to demonstrate the console UI and some use cases:
[Prototype](https://github.com/adamhuston/CS690-Project-BillSplitting/wiki/Prototype)

## 0.6 - Prioritization

All requirements stem from the business requirement: reducing time spent reconciling informal debts.

**High priority requirements:** Highest priority is assigned to requirements that are necessary to establish the minimum viable tool that meets the business requirements. Examples:
- [UC1-FR1](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/1) - The system shall allow the user to create a debt (High)
- [UC2-FR1](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/8) - The user shall record a payment with the system (High)
- [NFR1](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/27) - The system shall persist data between sessions (High)

**Medium priority requirements:** Medium priority is assigned to high value enhancements that are not strictly necessary to build the minimum viable tool. Examples:
- [UC1-FR5](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/5) - A debt shall include a date (Medium)
- [UC4-FR4](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/25) - The system shall allow filtering by person (Medium)
- [NFR3](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/29) - The system shall prevent invalid numeric input (Medium)

**Low priority requirements:** Low priority is assigned to minor features that extend higher-priority features and performance objectives. Examples:
- [UC1-FR7](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/7) - A debt may include a human-readable description (Low)
- [UC2-FR6](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/13) - The system shall mark a debt as "Settled" when fully paid (Low)
- [NFR2](https://github.com/adamhuston/CS690-Project-BillSplitting/issues/28) - The system shall load data in under 2 seconds (Low)
