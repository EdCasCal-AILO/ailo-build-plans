I want you to build this with me. The full plan is below.

1. Read the whole plan before writing any code. Then tell me in a few lines what you'll do, and ask me only the questions under "What to decide", if there are any. Three at most.
2. Build the parts in order, one at a time. After each one, run its check and show me the result before going on.
3. Follow the rules as written. Don't add features the plan doesn't ask for.
4. Make it a simple web page that works on phone and computer, with large text and easy-to-tap buttons. If the plan asks for something else, follow the plan. If you can only give me text, give me complete files and tell me how to open them.
5. At the end, run the plan's test and tell me honestly what wasn't done or checked.

---

# Plan: Practice for your test

## What it's for

For studying a test's official questions a little each day, and walking in with confidence. It works for the citizenship test or any other with a list of questions.

## Parts

In the order they're best built. The ones marked optional can be left out.

### Part 1: The list of questions

One file with each question, its accepted answers, its topic and where it came from.

Rules:
- Only the official list. No made-up questions or answers.
- It records the date it was checked and a link to the source.
- A program checks the list: questions that are repeated, unanswered or have no source.

Check: A question with no source isn't let in.

### Part 2: Practice

One question at a time: think, see the answer, and say whether you knew it.

Check: Ten questions take a few minutes, with no account.

### Part 3: Review at the right time

What you miss comes back in the same practice and the next day. What you know waits 1, 3, 7, 16 and 35 days.

Rules:
- Missing a question sends it back to the start.

Check: The missed one shows again today and once tomorrow.

### Part 4: With choices

Optional. Four answers to choose from. Needs: The list of questions.

Rules:
- Wrong ones are answers to other questions, never one that would also be right here.

Check: No wrong choice is among the accepted answers.

### Part 5: The mock test

Optional. With the real test's rules: how many are asked, how many you need, and when it ends. Needs: The list of questions.

Rules:
- The rules carry their source and date too.

Check: It stops as soon as you've passed or can't pass anymore, if the real one does.

### Part 6: Answers that change

Optional. Who holds an office, your state, your city: it says where to look and you write yours. Needs: The list of questions.

Rules:
- Never written from memory.

Check: Until you write it, that question stays out of the mock test.

### Part 7: Hear the question

Optional. With the phone's own voice, to practice by ear. Needs: Practice.

Check: If the phone has no voice in that language, the button doesn't show.

### Part 8: Your progress

How many you know, which are due today, and a copy for another phone.

Check: The copy opens on another phone and merges without losing anything.

## What's always true

- It doesn't promise you'll pass.
- It always says which version of the test this is and how to know if it's yours.

## The data

```
One question: { id, text, answers: [], topic, source, checked }. Progress: { id, wait, due }
```

## The screens

Top to bottom, on a phone. On a wide screen, the same with more space.

### Screen 1: Today

![Today](screens/en-1.svg)

- Heading: 10 due today
- Row: You know → 42 of 128
- Row: Back tomorrow → 6
- Main button: Start
- Secondary button: Take a mock test

### Screen 2: One question

![One question](screens/en-2.svg)

- Heading: What is the supreme law of the land?
- Text: Think of your answer.
- Main button: See the answer
- Secondary button: Listen
- Small note: 3 of 10

### Screen 3: The answer

![The answer](screens/en-3.svg)

- Heading: The Constitution
- Small note: Official list, question 2
- Main button: I knew it
- Secondary button: I didn't know it

## Hard cases

- The official list changes: Each question keeps its number; only what's different changes, and progress carries on.
- An answer in other words: The person decides whether it counts; the tool doesn't grade it.

## The final test

Do this: Practice 10 questions: miss the first and get the other 9 right.

You should see this: The first shows again in the same practice and once more tomorrow. The other 9 don't show tomorrow if you had already gotten them right before.

## What to decide

- Which test is it, and where is its official list?

## Not in the first version

- Advice on immigration paperwork.

This plan is free to use, change and share.
