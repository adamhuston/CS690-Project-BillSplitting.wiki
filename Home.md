# "Bill Splitting" project

A project for CS690

## 0.1 - Scenario

"A day in the life of Jamie"

### Morning

Jamie grabs a coffee and looks at the receipt from last night’s dinner with friends. They promised to split the bill, but Jamie ended up paying for everyone. “I need to remind them to send me their share,” Jamie mutters, folding the receipt into a wallet already cluttered with others.

### Late Morning

At work, Jamie gets a text from a roommate: “Hey, did you pay the internet bill? I’ll send you my share later.” Jamie thinks about it and realizes they already paid last week. They reply, “Yeah, I did. But don’t forget you still owe me for groceries too.”

The roommate sends a thumbs-up emoji. Jamie sighs, thinking about how often they forget who owes what.

### Lunch

During lunch, Jamie scrolls through a group chat with their friends. Someone asks, “Who paid for the concert tickets again? Was it Jamie?” Another friend chimes in: “I think I sent you the money already, right?”

Jamie opens their banking app to check and quickly loses track of all the transactions. “There has to be an easier way to keep this straight,” Jamie thinks.

### Afternoon

After work, Jamie stops by the store to grab snacks for the apartment. While waiting in line, they wonder if their roommate will actually pay them back this time. “I always end up covering more than I should,” Jamie mutters.

### Evening

Back home, Jamie tries to reconcile the bills for the apartment. There’s a stack of receipts, random Venmo payments, and unanswered texts. Frustrated, Jamie decides to call it a night, thinking, “I need a better way to track this stuff.”

## 0.2 -  Business Requirement

What the system must achieve to deliver value.

- **BR1**: Jamie needs a tool that can track shared debts and payments
    - *Specific*: This tool can be used to track specific debts and payments 
    - *Measurable*: For socially active users such as Jamie, the tool should reduce time spent reconciling the user's personal budget by at least 50%
    - *Actionable*: This tool will be prototyped as a console application for personal use

## 0.3 - Use Cases
### **UC1**: Record a debt
**Primary Actor**: User
**Trigger**: User wants to document that someone owes them money

#### UC1 Functional Requirements
- [UC1-FR1]() - The user can create a debt with the system
- [UC1-FR2]() - A debt shall have a debtor
- [UC1-FR3]() - A debt shall include a creditor (default is the user)
- [UC1-FR4]() - A debt shall have an amount
- [UC1-FR5]() - A debt shall include a date
- [UC1-FR6]() - A debt shall include a unique ID
- [UC1-FR7]() - A debt may include a human-readable description

### **UC2**: Record a credit
**Primary Actor**: User
**Trigger**: User receives a payment

#### UC2 Functional Requirements
- [UC2-FR1]() - A credit shall have a corresponding debt
- [UC2-FR1]() - A credit shall have a corresponding debt
- [UC2-FR1]() - A credit shall have a corresponding debt
- [UC2-FR1]() - A credit shall have a corresponding debt
- [UC2-FR1]() - A credit shall have a corresponding debt

### **UC3**: Record a bill
**Primary Actor**: User
**Trigger**: User receives a payment

#### UC3 Functional Requirements
- [UC3-FR1]() - A bill shall have a payee
- [UC2-FR1]() - A credit shall have a corresponding debt
- [UC2-FR1]() - A credit shall have a corresponding debt
- [UC2-FR1]() - A credit shall have a corresponding debt
- [UC2-FR1]() - A credit shall have a corresponding debt

### **UC3**: View summaries of transactions
**Primary Actor**: User
**Trigger**: User receives a payment

#### UC4 Functional Requirements
- [UC3-FR1]() - A bill shall have a payee
- [UC2-FR1]() - A credit shall have a corresponding debt
- [UC2-FR1]() - A credit shall have a corresponding debt
- [UC2-FR1]() - A credit shall have a corresponding debt
- [UC2-FR1]() - A credit shall have a corresponding debt

