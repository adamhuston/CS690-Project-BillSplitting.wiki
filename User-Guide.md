# User Guide
Select an action from the main menu. The main menu also shows a summary of outstanding debts and total owed.

## UC1: Record a Debt
Track money someone owes you.

1. Select **Record a Debt**
2. Select the debtor from the list of known people
3. Enter the amount owed (must be > 0)
4. Enter a date or press Enter for today
5. Optionally enter a description
6. The system confirms the debt with a unique ID

## UC2: Record a Payment
Record a payment received against one or more debts.

1. Select **Record a Payment**
2. The system displays all unsettled debts
3. Select a debt to allocate payment toward
4. Enter the payment amount (partial payments are supported)
5. Optionally allocate to additional debts
6. The system updates remaining balances; fully paid debts are marked as settled

## UC3: Record a Bill
Split a shared expense among participants, generating debts automatically.

1. Select **Record a Bill**
2. Enter the total amount
3. Enter a date or press Enter for today
4. Optionally enter a description
5. Add participants (minimum 2)
6. Review the summary showing each participant's equal share
7. Confirm to create the bill; the system generates a debt for each participant

## UC4: View Summaries
Review outstanding balances and transaction history.

1. Select **View Summaries**
2. Choose **Outstanding Debts** or **Transaction History**
   - **Outstanding Debts**: Shows all unsettled debts with remaining balances and total owed to you. Can be filtered by person.
   - **Transaction History**: Shows past transactions.

## Known Limitations
- All amounts are in USD only
- Bills are split equally among participants (no custom splits)