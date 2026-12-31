I want you to build this with me. The full plan is below.

1. Read the whole plan before writing any code. Then tell me in a few lines what you'll do, and ask me only the questions under "What to decide", if there are any. Three at most.
2. Build the parts in order, one at a time. After each one, run its check and show me the result before going on.
3. Follow the rules as written. Don't add features the plan doesn't ask for.
4. Make it a simple web page that works on phone and computer, with large text and easy-to-tap buttons. If the plan asks for something else, follow the plan. If you can only give me text, give me complete files and tell me how to open them.
5. At the end, run the plan's test and tell me honestly what wasn't done or checked.

---

# Plan: Ask companies to delete your data

## What it's for

For writing to companies that buy and sell personal data, and knowing which ones replied.

## Parts

In the order they're best built. The ones marked optional can be left out.

### Part 1: Where you live

A table with the law that applies, the deadline to reply and where to complain.

Rules:
- Each fact includes its official link and the date it was checked.
- Start with a single country or state, properly checked.

Check: If a place has no checked law, it says so and doesn't make one up.

### Part 2: The list of companies

Who to write to, their email for this, and where that came from.

Rules:
- The person removes any they like.

Check: No company appears without its source.

### Part 3: The letters

One per company, with the person's name and email and their local law.

Rules:
- A button opens each letter in their own email. The person sends it.
- Groups of 20 at most.

Check: No letter asks for or includes an address, phone number or ID.

### Part 4: Who replied

Where each one stands and when its deadline is.

Rules:
- Count deadlines in calendar dates, not hours.

Check: A 46-day-old letter with a 45-day deadline shows as overdue.

### Part 5: What to reply

Optional. Paste what they answered and it suggests a reply. Needs: Who replied.

Rules:
- If they ask for ID, suggest continuing in writing without sending it.

Check: The suggestion is always read and sent by hand.

## What's always true

- It never sends anything by itself or fills in forms on other sites.
- Everything stays on the device, with export and delete buttons.
- The law table is for information only, not legal advice.

## The data

```
One request: { company, email, source, status: "to send" | "sent" | "replied" | "done", sentOn, deadlineDays, notes }
```

## The screens

Top to bottom, on a phone. On a wide screen, the same with more space.

### Screen 1: The letters

![The letters](screens/en-1.svg)

- Heading: Two letters ready
- Row: Datamar → to send
- Row: Nexo Plus → to send
- Quote: Please delete all my personal data and stop selling it.
- Main button: Open in my email

### Screen 2: Where they stand

![Where they stand](screens/en-2.svg)

- Heading: One replied
- Row: Datamar → 12 days left
- Row: Nexo Plus → asks for ID
- Highlighted row: You don't need to send it. Ask to continue in writing.
- Main button: See the suggested reply

## Hard cases

- The company only takes a web form: Show the link and the minimum details; the person fills it in.

## The final test

Do this: Two made-up companies, Datamar and Nexo Plus. Nexo Plus asks for ID.

You should see this: There are two letters with only name and email, and for Nexo Plus it suggests continuing in writing without sending it.

## What to decide

- Which country or state do you live in? The first table covers only that place.

This plan is free to use, change and share.
