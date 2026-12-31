I want you to build this with me. The full plan is below.

1. Read the whole plan before writing any code. Then tell me in a few lines what you'll do, and ask me only the questions under "What to decide", if there are any. Three at most.
2. Build the parts in order, one at a time. After each one, run its check and show me the result before going on.
3. Follow the rules as written. Don't add features the plan doesn't ask for.
4. Make it a simple web page that works on phone and computer, with large text and easy-to-tap buttons. If the plan asks for something else, follow the plan. If you can only give me text, give me complete files and tell me how to open them.
5. At the end, run the plan's test and tell me honestly what wasn't done or checked.

---

# Plan: Make a quote

## What it's for

For sending a clear, well-presented price in a minute, from your phone.

## Parts

In the order they're best built. The ones marked optional can be left out.

### Part 1: The sheet

You write right on the sheet the client will see: your details, the client, the date and the items.

Rules:
- Each item has a description, a quantity and a price.
- The title can be changed: "Estimate", "Offer".

Check: What you see while writing matches what comes out in the PDF.

### Part 2: The math

Subtotal, discount, tax and total are calculated automatically.

Rules:
- Everything in whole cents. Each line is rounded on its own.
- The discount first, then the tax on what's left.
- The person sets the tax and its name. None is suggested.

Check: The test gives 301.29.

### Part 3: Your brand

Optional. Logo, color and details that stay for next time. Needs: The sheet.

Check: The second quote already has the logo and details.

### Part 4: Write it in one go

Optional. "3 taps at 120", typed or dictated, is split into item, quantity and price. Needs: The sheet.

Rules:
- It proposes, and one tap accepts. A number that may be a size ("12 gauge") isn't taken as a price.

Check: "3 taps at 120" gives 3 × 120 = 360.

### Part 5: Remember prices and clients

Optional. Typing an item or client you've used before brings back its details. Needs: The math.

Check: A repeated item brings its last price.

### Part 6: The ones you've made

Optional. They number themselves from 1. Copy one for another client. Needs: The math.

Rules:
- A copy gets a new number and no client.

Check: After 1 and 2, the copy is number 3.

### Part 7: The PDF

A clean page, with prices lined up, ready to share.

Rules:
- A long list flows to another page without splitting an item, and repeats the headings.
- Before saving it says what's missing, at the top of the sheet.

Check: With 40 items there are several pages and the total is on the last.

## What's always true

- Everything is stored in the browser, with one button to export a copy and another to delete it all.
- It's a quote, not an invoice, and doesn't pretend to be one.

## The data

```
One quote: { number, date, validUntil, client, items: [{ text, thousandths, cents }], discount, tax: { name, percent }, currency, notes }
```

## The screens

Top to bottom, on a phone. On a wide screen, the same with more space.

### Screen 1: The sheet

![The sheet](screens/en-1.svg)

- Heading: Quote 1
- Field: Client → Luna Café
- Row: 3 parts at 19.99 → 59.97
- Row: Visit → 250.00
- Secondary button: Add an item
- Row: Total → 301.29
- Main button: See the PDF

### Screen 2: Discount and tax

![Discount and tax](screens/en-2.svg)

- Heading: Discount and tax
- Field: Discount → 10%
- Field: Tax → 8%
- Row: Subtotal → 309.97
- Row: Discount → 31.00
- Row: Tax → 22.32
- Main button: Done

### Screen 3: Ready

![Ready](screens/en-3.svg)

- Heading: Ready to send
- Image: The finished page
- Main button: Share
- Secondary button: Save the PDF
- Secondary button: Copy for another client

## Hard cases

- Currencies without cents: Each currency knows how many decimals it uses.
- Very long text in an item: It wraps to another line; the price stays aligned.

## The final test

Do this: 3 parts at 19.99 and a 250.00 visit, with a 10% discount and 8% tax.

You should see this: Subtotal 309.97, discount 31.00, tax 22.32 and total 301.29.

## What to decide

- Which currency do you use, and which tax do you charge, if any?

## Not in the first version

- Taking payments online or making invoices.

## Free building blocks that help

- [pdf-lib](https://github.com/Hopding/pdf-lib) (MIT): building the PDF

This plan is free to use, change and share.
