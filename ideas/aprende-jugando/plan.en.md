I want you to build this with me. The full plan is below.

1. Read the whole plan before writing any code. Then tell me in a few lines what you'll do, and ask me only the questions under "What to decide", if there are any. Three at most.
2. Build the parts in order, one at a time. After each one, run its check and show me the result before going on.
3. Follow the rules as written. Don't add features the plan doesn't ask for.
4. Make it a simple web page that works on phone and computer, with large text and easy-to-tap buttons. If the plan asks for something else, follow the plan. If you can only give me text, give me complete files and tell me how to open them.
5. At the end, run the plan's test and tell me honestly what wasn't done or checked.

---

# Plan: Learn by playing

## What it's for

For learning a subject through a game where winning takes understanding it.

## Parts

In the order they're best built. The ones marked optional can be left out.

### Part 1: The subject and who it's for

One sentence: what's learned and who plays.

Rules:
- One concept per game.

Check: "Compound interest, for a beginner, on a phone."

### Part 2: The rules that teach

3 to 5 rules from the subject that decide who wins, each with its source.

Rules:
- A rule with no source stays out.
- If you can win without understanding the subject, the rules are wrong.

Check: Two strategies are compared with numbers: the one that understands the subject wins.

### Part 3: The game

One screen, short rounds, and decisions with visible effects.

Rules:
- You learn it by playing: no long explanations.
- Nothing important depends on color alone.

Check: The first decision comes in under 20 seconds.

### Part 4: At the end

It shows which decision changed the outcome and why.

Check: It names the exact round.

### Part 5: Test it with people

Two or three people play without help, and you fix what they didn't get.

Rules:
- Watch without explaining: if you have to explain, it isn't ready.

Check: Each one says in their own words what they learned.

### Part 6: Questions afterwards

Optional. Three optional questions on the subject, outside the game. Needs: At the end.

Check: They can be answered without replaying.

## What's always true

- The game is a folder that opens in any browser, offline.
- It never publishes itself.

## The data

```
One game: { round, seeds, decisions: [{ round, plant, spend }] }
```

## The screens

Top to bottom, on a phone. On a wide screen, the same with more space.

### Screen 1: One round

![One round](screens/en-1.svg)

- Heading: Round 3 of 6
- Bars with these values: 10,11,12.1
- Row: Your seeds → 12.1
- Text: Keep them, or spend half?
- Main button: Keep
- Secondary button: Spend

### Screen 2: The end

![The end](screens/en-2.svg)

- Heading: You finished with 16.1
- Bars with these values: 10,11,12.1,13.3,14.6,16.1
- Highlighted row: Keeping in round 3 added the most.
- Main button: Play again

## Hard cases

- Someone wins by chance: Play 100 times with random decisions; if that wins often, change the rules.

## The final test

Do this: Ten seeds that grow by a tenth each round, kept for five rounds.

You should see this: They end at 16.1. Spending half in round 3 leaves less.

## What to decide

- What should people learn, and who will play it first?

This plan is free to use, change and share.
