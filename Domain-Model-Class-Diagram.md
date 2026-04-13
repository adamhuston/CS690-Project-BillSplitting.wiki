# Class Diagram

<img width="1219" height="747" alt="class diagram" src="https://github.com/user-attachments/assets/061077d8-8912-4255-bf47-41849d36ba53" />

## Core Domain Classes

### User
- userId
- name

The system user. Primary actor in all use cases. Default creditor.

### Person
- personId
- name

Represents other people. The system needs to track many people.

### Bill
- billId
- totalAmount
- date

Splits into shares. Generates Debts.

### Debt
- debtId
- amount
- remainingBalance
- status
- date

Created by Bills. Reduced by Payments.

### Payment
- paymentId
- amount
- date

Reduce Debts. Can be partial. Can apply to multiple debts.

## Helper Classes
These classes improve clarity for relationships. 

### BillParticipant
- shareAmount

A Bill has multiple participants, each with a different share.

### PaymentAllocation
- allocatedAmount

A Payment can apply to multiple Debts. A Debt can receive multiple Payments.