I want you to build this with me. The full plan is below.

1. Read the whole plan before writing any code. Then tell me in a few lines what you'll do, and ask me only the questions under "What to decide", if there are any. Three at most.
2. Build the parts in order, one at a time. After each one, run its check and show me the result before going on.
3. Follow the rules as written. Don't add features the plan doesn't ask for.
4. Make it a simple web page that works on phone and computer, with large text and easy-to-tap buttons. If the plan asks for something else, follow the plan. If you can only give me text, give me complete files and tell me how to open them.
5. At the end, run the plan's test and tell me honestly what wasn't done or checked.

---

# Plan: Your team's weekly shifts

## What it's for

Whoever runs a small business plans shifts on paper or in the group chat, and there's always a gap or someone in two places at once. Here you build the week, see what's missing, and send a picture people can read on their phone.

## Parts

In the order they're best built. The ones marked optional can be left out.

### Part 1: The team

Each person with a short name, a color, and the days and hours they can work.

Rules:
- Up to 30 people. Color never stands alone: always with the name or initials.
- "Can't work" is set by day and by hours, and can apply to that week only.
- Removing someone doesn't erase their past weeks.

Check: Four people can be added in under a minute.

### Part 2: The week

One row per person and one column per day. Tap a square and set start and end.

Rules:
- Usual shifts ("morning", "evening") are saved and placed with one tap.
- On a phone you see one day at a time; on a computer, the whole week.
- A shift that goes past midnight belongs to the day it starts.
- Each business chooses which day its week starts.

Check: A Friday shift from 22:00 to 02:00 adds 4 hours and shows on Friday.

### Part 3: Warn about clashes

Marks anyone with two shifts at the same time, or a shift when they said they can't work.

Rules:
- The warning is on the square, in words and not only in color. It doesn't block saving.
- A shift that ends at 15:00 and one that starts at 15:00 don't clash.

Check: Ana 9 to 17 and again 15 to 18 on the same day: clash from 15 to 17.

### Part 4: See the gaps

Optional. Say how many people are needed at each hour, and it marks where you're short. Needs: The week.

Rules:
- Set it once per weekday and it repeats.
- It says how many and when: "Monday, 1 short from 17 to 18".
- Having extra people isn't an error: no warning.

Check: The test week marks a single gap: Monday from 17 to 18.

### Part 5: Hours per person

Optional. Adds up the week's hours, leaving out the break if it's unpaid. Needs: The week.

Rules:
- Count in whole minutes and show "7 h 30 min", not 7.5.
- No pay or overtime: the rules change from place to place.

Check: 9 to 17 with a 30-minute break is 7 h 30 min.

### Part 6: Send the week

A picture or a PDF of the week, ready for the group chat.

Rules:
- The text is readable on a phone without zooming. With more than 8 people it makes two pictures.
- Also one person's week, as text to paste into their chat.
- It shows the week's dates and the time it was made, so everyone knows which one is the latest.
- It doesn't show why someone can't work.

Check: Send the picture in a chat and every name and time is readable.

### Part 7: Copy to the next week

Optional. The new week starts like the last one, and you only change what's different. Needs: The week.

Rules:
- It doesn't copy a "can't work" that was for one week only.
- It checks clashes and gaps again with the new week's rules.

Check: Copy the week, change a shift, and the previous one stays the same.

## What's always true

- It works offline and everything stays on the device of whoever makes it.
- One button to save a copy and another to open it, because the browser can delete what's stored.
- Phone numbers and personal reasons aren't needed: it doesn't ask for them.

## The data

```
One week: { starts, shifts: [{ person, day, in, out, break }], needed: [{ day, from, to, count }] }, with times in minutes from midnight
```

## The screens

Top to bottom, on a phone. On a wide screen, the same with more space.

### Screen 1: The week

![The week](screens/en-1.svg)

- Heading: Week of January 4
- Pick one: Mon (selected), Tue, Wed, Thu
- Row: Ana → 9:00 to 17:00
- Row: Luis → 16:00 to 20:00
- Highlighted row: 1 short from 17:00 to 18:00
- Main button: Add a shift

### Screen 2: Add a shift

![Add a shift](screens/en-2.svg)

- Heading: Luis, Monday
- Pick one: Morning, Evening (selected), Other
- Field: Starts → 16:00
- Field: Ends → 20:00
- Small note: Adds 4 h. No clashes.
- Main button: Save

### Screen 3: Send

![Send](screens/en-3.svg)

- Heading: Ready for the group
- Image: The week in one picture
- Row: Ana → 37 h 30 min
- Row: Luis → 20 h
- Main button: Share
- Secondary button: Copy to next week

## Hard cases

- Daylight saving change: The shift keeps the clock time. Hours worked that night are checked by hand, with a note.
- Two people with the same name: Ask for one more initial.
- Two people swap a shift: Pick both shifts and swap them in one tap; warn if one of them can't work it.

## The final test

Do this: Monday: Ana 9 to 17 with a 30-minute break, Luis 16 to 20 with no break. 2 people are needed from 16 to 18.

You should see this: It must say: Ana 7 h 30 min, Luis 4 h, and one gap: 1 short from 17 to 18.

## What to decide

- What day does your week start, and what are your usual shifts?

## Not in the first version

- Building the schedule by itself.
- Pay, overtime and attendance.

## Free building blocks that help

- [pdf-lib](https://github.com/Hopding/pdf-lib) (MIT): saving as PDF

This plan is free to use, change and share.
