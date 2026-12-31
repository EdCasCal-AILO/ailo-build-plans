I want you to build this with me. The full plan is below.

1. Read the whole plan before writing any code. Then tell me in a few lines what you'll do, and ask me only the questions under "What to decide", if there are any. Three at most.
2. Build the parts in order, one at a time. After each one, run its check and show me the result before going on.
3. Follow the rules as written. Don't add features the plan doesn't ask for.
4. Make it a simple web page that works on phone and computer, with large text and easy-to-tap buttons. If the plan asks for something else, follow the plan. If you can only give me text, give me complete files and tell me how to open them.
5. At the end, run the plan's test and tell me honestly what wasn't done or checked.

---

# Plan: Dispute a charge you don't recognize

## What it's for

A charge shows up that you didn't make. You have to explain it in writing, and the proof is scattered across screenshots, emails and receipts. This tool puts it in order and makes one PDF: the letter, the facts by date, and the numbered proof.

## Parts

In the order they're best built. The ones marked optional can be left out.

### Part 1: First, tell the bank

The first thing on screen: call the number on the back of your card or use the official app, ask them to block the card, and write down the report number.

Rules:
- Three fields: day and time of the call, report number, and the deadline the bank gave.
- No deadlines by country. They change, and an old one does harm.
- It can be skipped, but a visible note stays until it's filled in.

Check: Without a report number, the summary says "Missing: tell the bank".

### Part 2: The charge

Name as shown, day, amount, currency and the last 4 digits of the card.

Rules:
- It never asks for the full number, the PIN or a code. If someone pastes 16 digits, it keeps the last 4.
- Before going on it asks: does anyone at home recognize it? Could it be a subscription under another name?
- A short list says what happened: I didn't make it, I was charged twice, the amount is wrong, what I bought never arrived, I had already canceled.

Check: A full card number, pasted in, becomes 4 digits and isn't stored anywhere.

### Part 3: The facts, by date

One line for each thing that happened: day, time if known, and a short sentence.

Rules:
- They sort themselves. Two without a time on the same day can be arranged by hand.
- It separates what the person knows from what they believe: "I think" is marked.

Check: Three facts entered out of order end up in order.

### Part 4: The proof

Screenshots, photos and PDFs, each linked to its fact and numbered.

Rules:
- Numbers start at 1 and follow the order of the facts. If something moves, they change everywhere at once.
- Before adding, offer to cover details the bank doesn't need.
- A fact with no proof stays, and says so: "no proof".

Check: Move a fact to the top and its proof becomes number 1 in the list, the letter and the PDF.

### Part 5: The letter

Half a page, already written from those details: which charge, what happened, what you ask for and which proof is attached.

Rules:
- It comes from a template, not from an AI: it only says what the person wrote.
- All of it can be edited. Details changed elsewhere change here too, without erasing the edits.
- It asks for a written reply and a case number. It doesn't threaten or quote laws.

Check: The test letter says 48.90 and March 3, just like the charge.

### Part 6: Spot what doesn't match

Optional. Compares the amounts and days entered and gives a warning. Needs: The proof.

Rules:
- It flags an amount that differs between the charge and a fact, a fact dated before the charge, and a date in the future.
- It only warns: sometimes the difference is the whole point.

Check: With 48.90 in the charge and 49.80 in a fact, the warning appears.

### Part 7: One single PDF

Page 1, the letter. Page 2, the facts with their proof numbers. Then one proof per page, with its number at the top.

Rules:
- Pages say "1 of 5".
- It stays under 10 MB so it can be emailed; if it doesn't fit, shrink the photos and say so.
- Letter or A4, depending on the place.

Check: With 3 pieces of proof, you get a 5-page PDF with the numbers in order.

### Part 8: Follow the case

Optional. What was sent, when, what they answered and the next date, with a calendar reminder. Needs: One single PDF.

Rules:
- Each reply from the bank is a new fact, so the next PDF already includes it.

Check: Log a reply and the new PDF has it on the facts page.

## What's always true

- Everything stays on the person's device, with one button to delete the whole case.
- The person sends it through their bank's official channel. The tool sends nothing.
- It doesn't promise the money back. It promises order.

## The data

```
One case: { bank: { call, report, deadline }, charge: { name, day, amount, currency, last4, reason }, facts: [{ id, day, time, text, certain, proof: [] }], letter }
```

## The screens

Top to bottom, on a phone. On a wide screen, the same with more space.

### Screen 1: The charge

![The charge](screens/en-1.svg)

- Heading: Which charge is it?
- Field: Name → STORE XQ 22
- Field: Day and amount → Mar 3, 48.90
- Pick one: Not mine (selected), Twice, Other
- Highlighted row: Missing: tell the bank
- Main button: Continue

### Screen 2: Facts and proof

![Facts and proof](screens/en-2.svg)

- Heading: What happened
- Row: Mar 3 · Charge made → 1
- Row: Mar 6 · I saw it → 2
- Row: Mar 6 · I called the bank → 3
- Secondary button: Add a fact
- Main button: See the letter

### Screen 3: The PDF

![The PDF](screens/en-3.svg)

- Heading: Your claim
- Image: 5 pages: letter, facts and 3 proofs
- Row: Size → 2.1 MB
- Main button: Save the PDF
- Secondary button: Change something

## Hard cases

- The charge shows two dates: Keep both: the purchase day and the day it was billed.
- Another currency: Enter the amount as it appears on the account and, if known, the original beside it.
- A very long screenshot: Split it over several pages with the same number: 2a, 2b.

## The final test

Do this: Made-up charge of 48.90 on March 3, 2027. Facts: March 6, I saw it; March 3, the charge was made; March 6 at 17:20, I called and got report A-1042. One screenshot each.

You should see this: It must give 5 pages: letter, facts in order (March 3, 6 and 6) and proofs 1, 2 and 3. The letter mentions 48.90 and A-1042.

## What to decide

- Will you use it only for bank charges, or also for purchases that never arrived?

## Not in the first version

- Sending the claim or calling the bank.
- Legal advice.

## Free building blocks that help

- [pdf-lib](https://github.com/Hopding/pdf-lib) (MIT): building the PDF

This plan is free to use, change and share.
