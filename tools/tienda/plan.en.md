I want you to build this with me. The full plan is below.

1. Read the whole plan before writing any code. Then tell me in a few lines what you'll do, and ask me only the questions under "What to decide", if there are any. Three at most.
2. Build the parts in order, one at a time. After each one, run its check and show me the result before going on.
3. Follow the rules as written. Don't add features the plan doesn't ask for.
4. Make it a simple web page that works on phone and computer, with large text and easy-to-tap buttons. If the plan asks for something else, follow the plan. If you can only give me text, give me complete files and tell me how to open them.
5. At the end, run the plan's test and tell me honestly what wasn't done or checked.

---

# Plan: Your shop's sales and debts

## What it's for

For knowing what you sold, what you spent and who owes you, without a notebook or spreadsheets.

## Parts

In the order they're best built. The ones marked optional can be left out.

### Part 1: Log a sale

Product and amount in two taps, or just the amount.

Rules:
- Each entry carries the day it was made; changing time zones doesn't move it.
- It saves instantly, even if the page closes right after.
- Amounts in whole cents.

Check: Log a sale, close the page, and it's there when you reopen.

### Part 2: What people owe

A sale is marked as owed with a name, and payments are logged separately.

Rules:
- A payment isn't another sale: it only lowers the debt.
- The balance isn't stored: it's worked out from the entries, so it can never drift.

Check: The test gives 75 sold and 20 owed to you.

### Part 3: Expenses

Optional. Stock, rent, anything, with its date. Needs: Log a sale.

Check: A 12 expense lowers what's left for the day, not what was sold.

### Part 4: Today, the week and the month

Sold, spent, what's left and what you're owed.

Rules:
- Anyone who closes late chooses when their day ends.

Check: A sale at 1:00 a.m. counts for yesterday if the day ends at 3:00 a.m.

### Part 5: Your products

Optional. It learns the prices of what you sell and, if you want, how many are left. Needs: Log a sale.

Check: Sell 2 of 10 and 8 are left.

### Part 6: Fix mistakes

Any entry can be changed or undone.

Check: Delete a sale and the day's total drops by the same amount.

### Part 7: Remind someone

Optional. A friendly message with the amount, which the person sends through their own chat. Needs: What people owe.

Rules:
- The tool sends nothing by itself.

Check: The message says 20, same as the balance.

### Part 8: Backup and Excel

One file with everything for another phone, and a spreadsheet for the accountant.

Rules:
- Opening the backup merges with what's there; it doesn't replace it.
- It reminds you to make a backup every week.

Check: Open the same backup twice and nothing is duplicated.

## What's always true

- It works offline.
- If the device is out of space, it says so and doesn't pretend it saved.
- It doesn't deal with taxes or accounting.

## The data

```
One entry: { id, type: "sale" | "payment" | "expense", day, cents, product, quantity, person, changedOn, deleted }
```

## The screens

Top to bottom, on a phone. On a wide screen, the same with more space.

### Screen 1: Today

![Today](screens/en-1.svg)

- Heading: Sold today: 75
- Row: Owed to you → 20
- Pick one: Coffee 15 (selected), Bread 10, Other
- Field: Amount → 30
- Pick one: Paid, Owed (selected)
- Main button: Log it

### Screen 2: Who owes you

![Who owes you](screens/en-2.svg)

- Heading: You're owed 20
- Row: Marta → 20
- Small note: Bought 30, paid 10.
- Main button: Log a payment
- Secondary button: Send a reminder

### Screen 3: The month

![The month](screens/en-3.svg)

- Heading: January
- Bars with these values: 40,65,30,80,55,75
- Row: Sold → 1,840
- Row: Spent → 620
- Row: Left → 1,220
- Secondary button: Save a backup

## Hard cases

- Two open tabs: They tell each other, and the newest change wins.
- Something deleted returns from an old backup: Deleted entries leave a mark, so they don't come back.

## The final test

Do this: Sell 45 paid and 30 owed by Marta. Then Marta pays 10.

You should see this: Sold today 75. You're owed 20. 55 came in.

## What to decide

- Which currency do you use, and what time do you close?

## Not in the first version

- Several sellers on different phones at once.
- Taking card payments.

This plan is free to use, change and share.
