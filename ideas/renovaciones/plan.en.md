I want you to build this with me. The full plan is below.

1. Read the whole plan before writing any code. Then tell me in a few lines what you'll do, and ask me only the questions under "What to decide", if there are any. Three at most.
2. Build the parts in order, one at a time. After each one, run its check and show me the result before going on.
3. Follow the rules as written. Don't add features the plan doesn't ask for.
4. Make it a simple web page that works on phone and computer, with large text and easy-to-tap buttons. If the plan asks for something else, follow the plan. If you can only give me text, give me complete files and tell me how to open them.
5. At the end, run the plan's test and tell me honestly what wasn't done or checked.

---

# Plan: No more surprise renewals

## What it's for

The free trial that turns paid, the charge that comes once a year, the service nobody uses anymore. You write down each subscription once, and your own calendar warns you a few days before each charge.

## Parts

In the order they're best built. The ones marked optional can be left out.

### Part 1: Add a subscription

Name, amount, currency, how often it charges and the day of the next charge.

Rules:
- Frequencies: weekly, monthly, every 3 months, every 6 months and yearly.
- Amounts are stored in whole cents, so totals come out exact.
- Name and amount are enough to save; what's missing is marked.

Check: A subscription can be added in under 20 seconds.

### Part 2: The next charge

Works out the coming charges by itself.

Rules:
- A charge on the 31st falls on the last day of shorter months, then goes back to the 31st.
- A yearly one on February 29 falls on the 28th in years without it.
- When a charge passes, it moves to the next date by itself.

Check: From January 31, 2027, next comes February 28 and then March 31.

### Part 3: What you pay

The total per month and per year, with the most expensive first.

Rules:
- Yearly amounts are divided by 12; weekly ones are multiplied by 52 and divided by 12.
- Add first and round at the end, only once.
- Each currency has its own total. They are never converted or mixed.

Check: The three in the test give 34.49 a month and 413.88 a year.

### Part 4: Free trials

Optional. Mark when the free period ends and what it will cost after. Needs: The next charge.

Rules:
- They go at the very top, with the days left.
- Their reminder comes no later than 3 days before.
- They don't count in what you already pay; they show apart: "if you let it continue, it adds this".

Check: A trial that ends in 4 days shows first and says "4 days".

### Part 5: The reminders

A file for your calendar with each repeating charge and its reminder a few days before.

Rules:
- 3 days before by default; it can be changed for each one.
- The title says what and how much: "Tomorrow…" is no use, "Music, 9.99, charges on the 28th" is.
- For a charge on the 29th, 30th or 31st, write the next 12 months one by one: a simple repeat skips the shorter months.
- Say clearly that if something changes here, it has to be saved to the calendar again.

Check: The reminder for the February 28 charge goes off on the 25th.

### Part 6: How to cancel

Optional. A place for each service's link and steps, written by the person. Needs: Add a subscription.

Rules:
- It doesn't make up links: if there's none, it suggests looking for "cancel" in the service's settings.
- When marked as canceled, it asks until what date it's already paid, and stops reminding.

Check: A canceled one leaves the total and stays under "Canceled".

### Part 7: What you stopped paying

Optional. Adds up what the canceled ones cost per year. Needs: What you pay.

Rules:
- It's a simple sum from the day you canceled, not a promise.

Check: Canceling the 14.50 a month one shows 174.00 a year.

## What's always true

- It doesn't connect to the bank or to email. The person writes their own.
- It never asks for card numbers: a nickname is enough, like "the blue one".
- Everything stays on the device, with a button to save a copy and open it on another.

## The data

```
One subscription: { id, name, cents, currency, every: "month", day, next, freeUntil, remindDays, card, cancel: { link, steps }, canceledOn }
```

## The screens

Top to bottom, on a phone. On a wide screen, the same with more space.

### Screen 1: Your subscriptions

![Your subscriptions](screens/en-1.svg)

- Heading: 34.49 a month
- Small note: 413.88 a year
- Highlighted row: Classes: free, 4 days left
- Row: Music, on the 28th → 9.99
- Row: Storage, Mar 10 → 120.00
- Main button: Add another

### Screen 2: Add

![Add](screens/en-2.svg)

- Heading: New subscription
- Field: Name → Music
- Field: How much → 9.99
- Pick one: Month (selected), Year, Other
- Field: Next charge → Feb 28, 2027
- Main button: Save

### Screen 3: Reminders

![Reminders](screens/en-3.svg)

- Heading: Your calendar reminds you
- Row: Classes → Feb 2
- Row: Music → Feb 25
- Row: Storage → Mar 7
- Main button: Save to my calendar
- Small note: If you change something, save it again.

## Hard cases

- The price goes up: Change it from a given date; earlier charges stay as they were.
- Someone else pays for it: An "I don't pay this" mark: it still reminds, but doesn't count in the total.
- The phone's calendar won't open the file: Offer to copy each reminder as text.

## The final test

Do this: Music: 9.99 a month, charged January 31, 2027. Storage: 120.00 a year, on March 10. Classes: free until February 5, then 14.50 a month. Today is February 1, 2027.

You should see this: If you let all three continue: 34.49 a month and 413.88 a year. Without Classes: 19.99 a month. Next Music charge: February 28, reminder on the 25th; the one after, March 31.

## What to decide

- How many days ahead do you want the reminder?

## Not in the first version

- Reading emails or bank statements.
- Canceling on the person's behalf.

This plan is free to use, change and share.
