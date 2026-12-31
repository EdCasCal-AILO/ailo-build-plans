I want you to build this with me. The full plan is below.

1. Read the whole plan before writing any code. Then tell me in a few lines what you'll do, and ask me only the questions under "What to decide", if there are any. Three at most.
2. Build the parts in order, one at a time. After each one, run its check and show me the result before going on.
3. Follow the rules as written. Don't add features the plan doesn't ask for.
4. Make it a simple web page that works on phone and computer, with large text and easy-to-tap buttons. If the plan asks for something else, follow the plan. If you can only give me text, give me complete files and tell me how to open them.
5. At the end, run the plan's test and tell me honestly what wasn't done or checked.

---

# Plan: See where your money goes

## What it's for

Open the file you download from your bank and see where the month went, without connecting your account.

## Parts

In the order they're best built. The ones marked optional can be left out.

### Part 1: Read the file

CSV and Excel to start.

Rules:
- Look at the contents, not the name: some banks call other things .xls.
- It finds the date, description and amount columns by itself.

Check: A file with five header lines reads correctly.

### Part 2: Understand the numbers

Decides whether dates are day/month or month/day, which mark separates decimals, and what went out or came in.

Rules:
- It decides using every line, not just the first.
- If it can't tell, it asks one single thing, with an example from the file.
- What it can't read is shown apart and not added up.

Check: "1.234,56" and "1,234.56" read as the same number, each in its own file.

### Part 3: Types of spending

Food, home, transport and so on, from the words in the description.

Rules:
- Fix it with one tap and it remembers for next time. What the person said always wins.

Check: Change one shop to "Food" and all its charges change.

### Part 4: The summary

Out, in, and where it went, by month.

Rules:
- Moving money between your own accounts isn't spending or income.
- Currencies are never mixed.

Check: The test gives 345.50 and 1000.

### Part 5: Charges that repeat

Optional. Shows subscriptions, whether any went up, and what may have been charged twice. Needs: The summary.

Check: A monthly charge that goes from 10 to 12 is flagged.

### Part 6: Several files

Optional. They're combined without counting shared days twice. Needs: The summary.

Check: The same file opened twice gives the same totals.

### Part 7: PDF statements

Optional. Reads those with text, by the position of each letter. Needs: Read the file.

Rules:
- It's hard and differs for each bank: leave it for last.

Check: A 3-page statement adds up to the total printed at the end.

### Part 8: Take it with you

Optional. An Excel or CSV file with every transaction and its type. Needs: The summary.

Rules:
- Text that starts like a formula is saved as text.

Check: The file opens and adds up to the same as the screen.

## What's always true

- The file never leaves the device and nothing connects to the bank.
- Nothing is stored unless the person asks.
- Every total can be tapped to show the lines it came from.

## The data

```
One transaction: { day, text, cents, currency, direction: "out" | "in" | "transfer", type, line }
```

## The screens

Top to bottom, on a phone. On a wide screen, the same with more space.

### Screen 1: Open

![Open](screens/en-1.svg)

- Heading: Where does your money go?
- Image: Drop your bank's file
- Main button: Choose the file
- Secondary button: See an example
- Small note: It doesn't connect to your bank.

### Screen 2: One question

![One question](screens/en-2.svg)

- Heading: What day is 03/04?
- Quote: 03/04 STORE 45.50
- Main button: April 3
- Secondary button: March 4

### Screen 3: The month

![The month](screens/en-3.svg)

- Heading: 345.50 went out
- Bars with these values: 300,45
- Row: Home → 300.00
- Row: Food → 45.50
- Row: Came in → 1,000.00
- Secondary button: Save to Excel

## Hard cases

- Paying the credit card: It counts as "Card" until that card's own file is opened too.
- A refund: It lowers spending in its type; it isn't income.

## The final test

Do this: 1000 comes in, 300 goes out for rent and 45.50 for food, and you move 200 to savings.

You should see this: 345.50 out, 1000 in, and the 200 doesn't count.

## What to decide

- Which bank is your file from? Remove personal details and paste 5 lines to test with.

## Not in the first version

- Connecting to the bank.
- Investment advice.

## Free building blocks that help

- [SheetJS](https://git.sheetjs.com/sheetjs/sheetjs) (Apache-2.0): reading Excel

This plan is free to use, change and share.
