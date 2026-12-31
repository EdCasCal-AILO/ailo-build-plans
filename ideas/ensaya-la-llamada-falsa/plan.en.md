I want you to build this with me. The full plan is below.

1. Read the whole plan before writing any code. Then tell me in a few lines what you'll do, and ask me only the questions under "What to decide", if there are any. Three at most.
2. Build the parts in order, one at a time. After each one, run its check and show me the result before going on.
3. Follow the rules as written. Don't add features the plan doesn't ask for.
4. Make it a simple web page that works on phone and computer, with large text and easy-to-tap buttons. If the plan asks for something else, follow the plan. If you can only give me text, give me complete files and tell me how to open them.
5. At the end, run the plan's test and tell me honestly what wasn't done or checked.

---

# Plan: Practice the fake call

## What it's for

For practicing as a family what to say and do when a familiar voice urgently asks for money.

## Parts

In the order they're best built. The ones marked optional can be left out.

### Part 1: Ask first

The other person says yes, and you agree on a code word in person.

Rules:
- The word is never typed here or in any chat.

Check: There's no field to type it in.

### Part 2: Three scenes

Short scripts with made-up names, each with two warning signs.

Rules:
- They all start with "REHEARSAL".
- A person writes and checks them; none are used unread.

Check: Each scene takes under a minute to read.

### Part 3: Who does what

One reads, one practices, and one answers the usual number.

Rules:
- With two people, the reader also answers.

Check: Each person's screen shows only their part.

### Part 4: The rounds

First as if it were happening to someone else. Then the call: hang up, dial the usual number and ask for the word.

Rules:
- Saying "stop" ends it at any moment, and the button is always visible.

Check: "Stop" leaves the scene with one tap.

### Part 5: If nobody answers

Optional. Another scene where the usual number doesn't answer: call another trusted person and pay nothing. Needs: The rounds.

Check: The scene ends with no payment.

### Part 6: The sheet by the phone

A page to print with the line for hanging up and blanks to fill in by hand.

Check: It fits on one page, in large print.

### Part 7: Repeat in a month

Optional. A reminder for the calendar. Needs: The sheet by the phone.

Check: The file opens in the phone's calendar.

## What's always true

- It never imitates or clones anyone's voice, even with permission.
- It's never a surprise: everyone knows it's a rehearsal.
- It doesn't grade anyone or say they failed.

## The data

```
One scene: { title, text, signs: [2], round }. Nothing personal is stored.
```

## The screens

Top to bottom, on a phone. On a wide screen, the same with more space.

### Screen 1: The call

![The call](screens/en-1.svg)

- Heading: Rehearsal, round 2
- Quote: Hi, it's your cousin. I'm traveling and lost my wallet. I need help right now. Don't tell anyone.
- Main button: They hung up
- Secondary button: Stop

### Screen 2: The sheet

![The sheet](screens/en-2.svg)

- Heading: By the phone
- Highlighted row: "I'm going to hang up and call your number."
- Row: Usual number → ________
- Row: If no answer → ________
- Main button: Print

## Hard cases

- Someone gets upset: Stop, talk about it, and there's no need to finish.

## The final test

Do this: Read the cousin scene with two people. The one practicing hangs up and calls the saved number.

You should see this: At the end it shows the two signs, "right now" and "don't tell anyone", and the sheet ready to print.

This plan is free to use, change and share.
