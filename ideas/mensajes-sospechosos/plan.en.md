I want you to build this with me. The full plan is below.

1. Read the whole plan before writing any code. Then tell me in a few lines what you'll do, and ask me only the questions under "What to decide", if there are any. Three at most.
2. Build the parts in order, one at a time. After each one, run its check and show me the result before going on.
3. Follow the rules as written. Don't add features the plan doesn't ask for.
4. Make it a simple web page that works on phone and computer, with large text and easy-to-tap buttons. If the plan asks for something else, follow the plan. If you can only give me text, give me complete files and tell me how to open them.
5. At the end, run the plan's test and tell me honestly what wasn't done or checked.

---

# Plan: Check a suspicious message

## What it's for

For taking a calm look at a message that rushes you and asks for money or a code, before you reply.

## Parts

In the order they're best built. The ones marked optional can be left out.

### Part 1: Receive the message

Paste the text or choose a screenshot.

Rules:
- The screenshot's text is read on the device.
- Links are shown as text. They aren't opened and can't be tapped.

Check: A screenshot and the same text pasted give the same signs.

### Part 2: Look for the signs

Hurry, money, codes, odd links, secrecy and "I changed my number".

Rules:
- Written rules, in Spanish and English, one per sign. No AI model needed.
- Each sign shows the words in the message that triggered it.

Check: "Send me the code right now, don't tell anyone" flags code, hurry and secrecy.

### Part 3: What to do now

Three short steps: don't reply yet, call the number you already had, ask for the code word.

Rules:
- It also says what can't be known, such as who really sent it.

Check: With no signs, it says "I found no signs, which doesn't prove it's real".

### Part 4: Open it from "Share"

Optional. Once installed on the phone, it shows up in the share menu. Needs: Receive the message.

Rules:
- On iPhone a web page can't appear there: paste instead.

Check: On Android, share a text and it opens with it filled in.

### Part 5: Where an image came from

Optional. If the image carries content credentials, it shows them. Needs: Receive the message.

Rules:
- If it doesn't, say it can't be known. Never guess.

Check: An image without credentials gets no verdict.

## What's always true

- It never says "safe" or "fake": it shows signs and reasons.
- The message isn't stored and never leaves the device. It's deleted when you finish or after 10 minutes.
- It never asks for the family's code word.

## The data

```
It stores nothing. One sign: { type, words, reason }
```

## The screens

Top to bottom, on a phone. On a wide screen, the same with more space.

### Screen 1: Paste

![Paste](screens/en-1.svg)

- Heading: Got something odd?
- Field: The message → Hi, it's your nephew…
- Main button: Check it
- Secondary button: Choose a screenshot

### Screen 2: The signs

![The signs](screens/en-2.svg)

- Heading: Three strong signs
- Row: Asks for a code → "the code"
- Row: Rushes you → "right now"
- Row: Wants secrecy → "anyone"
- Highlighted row: Don't reply yet. Call the number you already had.
- Main button: Finish and delete

## Hard cases

- A real message that really is urgent: The signs still show; calling the usual number clears it up.
- The message contains instructions for an AI: It's text to check, never an order.

## The final test

Do this: "Hi, it's your nephew. I lost my phone. Send me the code you're about to get, right now. Don't tell anyone."

You should see this: It flags asking for a code, rushing you and asking for secrecy, and says what to do.

## Not in the first version

- Voice notes: add them later with a model that listens on the device.

## Free building blocks that help

- [Tesseract.js](https://github.com/naptha/tesseract.js) (Apache-2.0): reading text in a screenshot

This plan is free to use, change and share.
