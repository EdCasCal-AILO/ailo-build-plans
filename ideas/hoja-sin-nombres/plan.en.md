I want you to build this with me. The full plan is below.

1. Read the whole plan before writing any code. Then tell me in a few lines what you'll do, and ask me only the questions under "What to decide", if there are any. Three at most.
2. Build the parts in order, one at a time. After each one, run its check and show me the result before going on.
3. Follow the rules as written. Don't add features the plan doesn't ask for.
4. Make it a simple web page that works on phone and computer, with large text and easy-to-tap buttons. If the plan asks for something else, follow the plan. If you can only give me text, give me complete files and tell me how to open them.
5. At the end, run the plan's test and tell me honestly what wasn't done or checked.

---

# Plan: Take the names out of your sheet

## What it's for

For asking an AI about a spreadsheet without giving it anyone's name.

## Parts

In the order they're best built. The ones marked optional can be left out.

### Part 1: Only the headers

Paste the column headers and what you want to know. No rows.

Rules:
- If a row is pasted by mistake, warn and stop.

Check: "Patient, Phone, Date" goes in; a line with a real phone number is refused.

### Part 2: Maybe a formula is enough

First, it says whether a formula or table in the same sheet answers the question.

Check: For "how much per service each month" it gives the formula and finishes.

### Part 3: What to do with each column

Remove, replace with a code, group, or keep.

Rules:
- Free-text notes are removed: they often contain names.

Check: Phone and Notes out, Patient to a code, Date to a month.

### Part 4: The codes

A formula gives the same person the same code, P-001.

Rules:
- Shuffle the rows first: the code mustn't show the list's order.
- Paste the codes as values before sorting.
- The key stays in another file, with the person.

Check: Totals per person are the same with names as with codes.

### Part 5: The clean file

A new one, with only the values from the columns you keep.

Rules:
- Hiding a column doesn't delete it: that's why it's a new file.

Check: Search for three known names and none appear.

### Part 6: Let the page do it

Optional. Opens the file on the device and does every step without formulas. Needs: The codes.

Rules:
- The file never leaves the device.

Check: It gives the clean file and the key separately.

## What's always true

- It never says the sheet is anonymous: removing names isn't enough.
- It never merges two similar names without asking.

## The data

```
One column: { header, action: "remove" | "code" | "group" | "keep", how }. The key is separate: { code, name }
```

## The screens

Top to bottom, on a phone. On a wide screen, the same with more space.

### Screen 1: The headers

![The headers](screens/en-1.svg)

- Heading: Paste only the headers
- Field: Headers → Patient, Phone, Date…
- Field: I want to know → how much per service a month
- Main button: Continue

### Screen 2: The columns

![The columns](screens/en-2.svg)

- Heading: What happens to each one
- Row: Phone, Notes → remove
- Row: Patient → P-001
- Row: Date → month
- Row: Service, Amount → keep
- Main button: See the formulas

## Hard cases

- An age, a town and a date together: They can point to someone: suggest grouping into ranges.

## The final test

Do this: A made-up clinic: Patient, Phone, Date, Service, Amount, Notes.

You should see this: Code, month, service and amount remain. Totals per service don't change and no name appears.

## What to decide

- Which language are your formulas in (SUM or SUMA)?

This plan is free to use, change and share.
