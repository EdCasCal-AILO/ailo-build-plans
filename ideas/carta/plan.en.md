I want you to build this with me. The full plan is below.

1. Read the whole plan before writing any code. Then tell me in a few lines what you'll do, and ask me only the questions under "What to decide", if there are any. Three at most.
2. Build the parts in order, one at a time. After each one, run its check and show me the result before going on.
3. Follow the rules as written. Don't add features the plan doesn't ask for.
4. Make it a simple web page that works on phone and computer, with large text and easy-to-tap buttons. If the plan asks for something else, follow the plan. If you can only give me text, give me complete files and tell me how to open them.
5. At the end, run the plan's test and tell me honestly what wasn't done or checked.

---

# Plan: Understand an official letter

## What it's for

A long letter arrives from an office and it's hard to tell whether it asks for something, whether there's anything to pay, or by when. This tool reads it, answers those three questions in plain words, and puts the exact sentence from the letter next to each answer.

## Parts

In the order they're best built. The ones marked optional can be left out.

### Part 1: Open the letter

A photo, a PDF or pasted text becomes text you can correct.

Rules:
- Anything it isn't sure about is marked. A word is never filled in by guessing.
- The photo stays beside the text, so you can compare without leaving the screen.
- Before going on, the person confirms the dates and amounts that were read.

Check: A photo of a printed letter gives the full text, with doubtful words marked.

### Part 2: The three answers

What it says, what it asks and by when, in that order. At the top, one line: "It asks you for something" or "It only informs you".

Rules:
- The AI may only use the letter. If something isn't there, the answer is "The letter doesn't say".
- Every answer comes with its sentence copied letter by letter.
- It gives no advice on whether to pay, sign or appeal.

Check: The test letter gives three answers, each with its sentence.

### Part 3: Check every sentence

A program, not the AI, looks for each sentence inside the letter.

Rules:
- Spaces and line breaks are ignored when comparing; words and numbers are not.
- An answer whose sentence isn't in the letter is shown separately, under "Not checked". It is never mixed with the others.
- Tapping an answer highlights its sentence in the letter.

Check: Change one number in a sentence and that answer moves to "Not checked".

### Part 4: The last day

Optional. Turns "before the 16th" or "by the 16th" into a calendar day. Needs: Check every sentence.

Rules:
- "Before the 16th" means the 15th. "By the 16th" means the 16th.
- A period in days ("ten business days") is not calculated: show the sentence and tell the person to ask the office when it starts.
- It always reminds the person to check that the office is open that day.

Check: "Before April 16, 2027" gives Thursday, April 15, 2027.

### Part 5: Save the date

Optional. A calendar file with the last day and a reminder one week before. Needs: The last day.

Rules:
- The event's description carries the sentence from the letter.
- It can also be copied as one line, because some phones won't open that file.

Check: The file opens in a calendar and lands on the right day.

### Part 6: The AI on your own device

Optional. An open model reads the letter without sending it anywhere. Needs: The three answers.

Rules:
- Say how big it is before downloading, and download it only once.
- If the device can't run it, offer the other way: copy a message, paste it into an AI chat, and bring the answer back here to be checked.

Check: With the internet off, a letter that's already open is still explained.

## What's always true

- Before opening the letter, ask the person to cover ID, account numbers and codes if an AI chat will be used.
- Nothing is kept on closing unless the person asks.
- It never opens the letter's links or codes, and never uses its phone numbers: it tells the person to find the official contact elsewhere.
- It never says a letter is genuine. A fake one can be explained well too.

## The data

```
One letter: { name, text, doubts, answers: [{ question, answer, sentence, checked }], lastDay }
```

## The screens

Top to bottom, on a phone. On a wide screen, the same with more space.

### Screen 1: Open the letter

![Open the letter](screens/en-1.svg)

- Heading: Understand your letter
- Image: Photo of the letter
- Main button: Take a photo
- Secondary button: Open a PDF
- Secondary button: Paste the text
- Small note: What you open stays on your device.

### Screen 2: Check what was read

![Check what was read](screens/en-2.svg)

- Heading: Was it read correctly?
- Image: The letter, with one line marked
- Highlighted row: April 16, 2027
- Row: Counter 3 → OK
- Main button: Yes, that's right
- Secondary button: Fix it

### Screen 3: The answers

![The answers](screens/en-3.svg)

- Heading: It asks you for something
- Text: Take proof of address to counter 3.
- Quote: "Submit proof of address at counter 3"
- Highlighted row: Last day: Thursday, April 15
- Main button: Save the date
- Secondary button: See the letter

## Hard cases

- Handwriting or a stamp on top: Mark it as doubtful and ask the person to type it.
- Two deadlines: Show both, each with what it asks for.
- The letter is in another language: The answer goes in the person's language; the sentence stays in the original, with its translation below.

## The final test

Do this: Made-up letter: "Valdelirio Water Office. Your reduced rate expires on April 30, 2027. To keep it, submit proof of address at counter 3 before April 16, 2027. This letter is not a request for payment."

You should see this: It must say: it asks you for something; nothing to pay; take proof of address to counter 3; last day, Thursday, April 15, 2027.

## What to decide

- Do you want the AI to run on your device, or would you rather paste your AI chat's answer? The second is much quicker to build.

## Not in the first version

- Replying to the letter.
- Counting business days or holidays.

## Free building blocks that help

- [tesseract.js](https://github.com/naptha/tesseract.js) (Apache-2.0): reading the photo
- [pdf.js](https://github.com/mozilla/pdf.js) (Apache-2.0): reading a PDF
- [Transformers.js](https://github.com/huggingface/transformers.js) (Apache-2.0): running a model in the browser

This plan is free to use, change and share.
