# Class Diagram

<img width="570" height="315" alt="domains" src="https://github.com/user-attachments/assets/d0845b17-a819-4a54-ae3d-1210730f650b" />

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