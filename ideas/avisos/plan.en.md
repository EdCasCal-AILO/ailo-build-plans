I want you to build this with me. The full plan is below.

1. Read the whole plan before writing any code. Then tell me in a few lines what you'll do, and ask me only the questions under "What to decide", if there are any. Three at most.
2. Build the parts in order, one at a time. After each one, run its check and show me the result before going on.
3. Follow the rules as written. Don't add features the plan doesn't ask for.
4. Make it a simple web page that works on phone and computer, with large text and easy-to-tap buttons. If the plan asks for something else, follow the plan. If you can only give me text, give me complete files and tell me how to open them.
5. At the end, run the plan's test and tell me honestly what wasn't done or checked.

---

# Plan: School notices in your calendar

## What it's for

The school sends a long notice, and what matters is buried in it: which day, what time and what to bring. This tool pulls out each date with the sentence it came from, warns when something doesn't add up, and gets it ready for the calendar.

## Parts

In the order they're best built. The ones marked optional can be left out.

### Part 1: Paste the notice

The text of a message or email, and the day it was sent.

Rules:
- The day it was sent is required: it settles the year and what "Thursday" means.
- Ask the person to remove names, phone numbers and other children's details before pasting.

Check: A one-page notice pastes in whole and keeps its lines.

### Part 2: Photo of the paper

Optional. A printed notice or a screenshot becomes text. Needs: Paste the notice.

Rules:
- Doubtful numbers are marked and the person confirms them against the photo.

Check: A photographed notice gives the same result as its pasted text.

### Part 3: Find the dates

One card for each item: title, day, time, place, what to bring and the original sentence.

Rules:
- It understands "Thursday, March 11", "3/11", "tomorrow" and "this Friday", counting from the day of the notice.
- "3/11" can be March 11 or November 3. Use the school's order, and ask about it only once.
- At the end it says how many dates it found, so a missing one gets noticed.

Check: The test notice gives three cards.

### Part 4: Check that it adds up

Compares the weekday with the date before accepting anything.

Rules:
- If they don't match, the card goes to "Ask the school" with both options. It doesn't choose for the person.
- "Next Friday" or a deadline with no day goes there too.
- A date that has already passed is shown dimmed, not deleted.

Check: "Tuesday, March 17", 2027 doesn't go into the calendar: that 17th is a Wednesday.

### Part 5: Approve each one

The person fixes, removes or approves each card.

Rules:
- Nothing goes to the calendar without approval.
- One tap on a card opens the notice at that sentence.

Check: Remove a card, undo, and it comes back the same.

### Part 6: Take them to the calendar

One calendar file with everything approved, or one line per date to copy.

Rules:
- Items with a time use the school's local time. Items without one take the whole day.
- The reminder goes off the evening before, because that's when things get packed.
- Opening the same notice twice doesn't create duplicates: each event has a fixed identifier.

Check: The file opens in two different calendars with the right days and times.

### Part 7: Remember what's saved

Optional. On next week's notice, it marks what you already put in the calendar. Needs: Take them to the calendar.

Rules:
- It stores titles and dates, never the whole notice.

Check: The same notice pasted a week later shows as "Already saved".

## What's always true

- Everything happens on the person's own phone or computer.
- For dismissals, pickups and permission slips, the school has the last word. The tool says so on those cards.
- It doesn't reply to the school, sign permission slips or open links.

## The data

```
One date: { id, title, day, time, place, bring: [], sentence, state: "to review" | "approved" | "ask" }
```

## The screens

Top to bottom, on a phone. On a wide screen, the same with more space.

### Screen 1: Paste the notice

![Paste the notice](screens/en-1.svg)

- Heading: What did the school send?
- Field: Notice → On Thursday, March 11, dismissal…
- Field: Sent on → March 8, 2027
- Main button: Find the dates
- Secondary button: Use a photo

### Screen 2: Review

![Review](screens/en-2.svg)

- Heading: 3 dates
- Row: Early dismissal → Thu 11, 12:30
- Quote: "On Thursday, March 11, dismissal is at 12:30."
- Row: Fair → Fri 12
- Highlighted row: Ask: Tuesday 16 or Wednesday 17?
- Main button: Approve 2

### Screen 3: To the calendar

![To the calendar](screens/en-3.svg)

- Heading: Ready
- Row: Early dismissal → Thu 11
- Row: Fair: white T-shirt, water → Fri 12
- Main button: Save to my calendar
- Secondary button: Copy as text
- Small note: Reminds you the evening before.

## Hard cases

- An activity over several days: One event, from the first day to the last.
- The school corrects a date: The event keeps its identifier and changes day; warn that the old one must be deleted if the calendar doesn't update it.
- Two children in different classes: A short label on each card ("Class 2"), without names.

## The final test

Do this: Made-up notice from March 8, 2027: "On Thursday, March 11, dismissal is at 12:30. Friday the 12th is the fair: bring a white T-shirt and a bottle of water. Family meeting: Tuesday, March 17, 18:00."

You should see this: It must give two dates that are ready and one to ask about: March 17, 2027 is a Wednesday.

## What to decide

- Does your school write dates day/month or month/day?
- When do you want the reminder: the evening before or that morning?

## Not in the first version

- Connecting to email or to the group chat.
- Writing straight into the calendar.

## Free building blocks that help

- [tesseract.js](https://github.com/naptha/tesseract.js) (Apache-2.0): reading the photo

This plan is free to use, change and share.
