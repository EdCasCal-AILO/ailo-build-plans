I want you to build this with me. The full plan is below.

1. Read the whole plan before writing any code. Then tell me in a few lines what you'll do, and ask me only the questions under "What to decide", if there are any. Three at most.
2. Build the parts in order, one at a time. After each one, run its check and show me the result before going on.
3. Follow the rules as written. Don't add features the plan doesn't ask for.
4. Make it a simple web page that works on phone and computer, with large text and easy-to-tap buttons. If the plan asks for something else, follow the plan. If you can only give me text, give me complete files and tell me how to open them.
5. At the end, run the plan's test and tell me honestly what wasn't done or checked.

---

# Plan: Learn step by step

## What it's for

For really understanding a subject, one idea at a time, starting from what you don't know yet.

## Parts

In the order they're best built. The ones marked optional can be left out.

### Part 1: The course in one file

Chapters, ideas, questions, and the mistake behind each wrong answer.

Rules:
- Everything is written in advance and checked by someone who knows the subject.
- Start with a single chapter of five ideas.

Check: A program checks that every wrong answer has its explanation.

### Part 2: Find where to start

Optional. 3 to 6 short questions to skip what you already know. Needs: The course in one file.

Check: Whoever gets chapter 1 right starts at 2.

### Part 3: One idea at a time

First a question to guess, then the explanation, then a new case.

Rules:
- The guess never counts as a mistake.

Check: The new case doesn't repeat the explanation's example.

### Part 4: Fix the mistaken idea

It says which idea led to that answer and fixes it in two sentences.

Rules:
- It never scolds.

Check: Two different wrong answers get two different explanations.

### Part 5: Review later

Optional. What was hard comes back over the next few days. Needs: Fix the mistaken idea.

Check: What you missed today shows up tomorrow.

### Part 6: The map

The chapters with their numbers and which one is next.

Check: Close it and it resumes at the same idea.

## What's always true

- No points, streaks or prizes.
- Progress stays on the device.

## The data

```
One idea: { id, guess, explain, case: { question, options: [{ text, right, mistake, fix }] } }
```

## The screens

Top to bottom, on a phone. On a wide screen, the same with more space.

### Screen 1: Guess

![Guess](screens/en-1.svg)

- Heading: Chapter 1, idea 2
- Text: Does an AI look up every answer online?
- Secondary button: Yes
- Secondary button: No
- Small note: A guess doesn't count as a mistake.

### Screen 2: The fix

![The fix](screens/en-2.svg)

- Heading: Almost
- Text: You picked "It always knows". That comes from thinking it searches everything.
- Highlighted row: It learns from texts up to a date. It only searches if it has that tool.
- Main button: Try another case

## Hard cases

- Someone gets it right by luck: Ask how sure they are; if they weren't, that idea goes into review.

## The final test

Do this: Miss the new case by picking "It always knows".

You should see this: It names that idea, fixes it in two sentences, and brings it back tomorrow.

## What to decide

- Which subject do you want, and who can check that it's right?

## Not in the first version

- Explanations written by an AI on the spot.

This plan is free to use, change and share.
