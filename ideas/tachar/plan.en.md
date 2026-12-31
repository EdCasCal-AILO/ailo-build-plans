I want you to build this with me. The full plan is below.

1. Read the whole plan before writing any code. Then tell me in a few lines what you'll do, and ask me only the questions under "What to decide", if there are any. Three at most.
2. Build the parts in order, one at a time. After each one, run its check and show me the result before going on.
3. Follow the rules as written. Don't add features the plan doesn't ask for.
4. Make it a simple web page that works on phone and computer, with large text and easy-to-tap buttons. If the plan asks for something else, follow the plan. If you can only give me text, give me complete files and tell me how to open them.
5. At the end, run the plan's test and tell me honestly what wasn't done or checked.

---

# Plan: Hide private details before you share

## What it's for

You send a receipt or a statement, and your account number, your address or a face goes with it. Drawing a bar on top isn't always enough: the text may still be underneath. This tool makes a new copy where the hidden parts no longer exist.

## Parts

In the order they're best built. The ones marked optional can be left out.

### Part 1: Open the file

A PDF, a photo or a screenshot, with all its pages in view.

Rules:
- A PDF with a password asks for it and doesn't keep it.
- The original is never changed.

Check: A 20-page PDF opens and scrolls smoothly.

### Part 2: Cover with a finger

Dragging makes a black rectangle. It can be moved, resized and removed.

Rules:
- Tapping a word covers all of it, with a little margin, so no letter shows.
- Always solid black. Blurred or pixelated text can sometimes be recovered.
- Undo and redo, and two-finger zoom.

Check: Cover a word on a rotated page and it stays in place.

### Part 3: Find and cover everywhere

Optional. Type a name or a number and it gets covered on every page. Needs: Cover with a finger.

Rules:
- Ignores case, accents, spaces and hyphens: "4417 2210" also finds "4417-2210".
- Shows each place before covering it, and says how many there are.
- A photo or a scanned page has no text to search: say so, and cover it by hand.

Check: A number that appears on two pages is covered on both.

### Part 4: Suggest what to cover

Optional. Suggests emails, phone numbers, long numbers and QR codes. Needs: Find and cover everywhere.

Rules:
- It only suggests. The person accepts each one.
- It never says "that's everything": it says "check every page".

Check: On the test page it suggests the email and the account, and covers nothing by itself.

### Part 5: Remove it for real

Each page is redrawn as an image with the black already painted in, and a new file is built from those images.

Rules:
- Every page goes through this, even untouched ones: a PDF can carry the same text hidden somewhere else.
- The new file carries no author, date, location, comments, attachments or form fields.
- Warn first: text can no longer be selected in the copy.

Check: In the new PDF, searching for or copying the covered number finds nothing.

### Part 6: Check before saving

The tool opens its own copy and looks for what was covered.

Rules:
- If it finds anything, it won't save and says on which page.
- It asks the person to look at each page once, because anything not covered is still there.

Check: Skip the previous step on purpose and the tool refuses to save.

### Part 7: Save or share

A new copy, as PDF or image, with the phone's share button.

Rules:
- The file gets a new name ("covered-document"): the original one sometimes contains the person's name.
- Pages print sharp: 200 dots per inch.

Check: The copy opens in another program and reads well when printed.

## What's always true

- Nothing is uploaded. What was opened is forgotten on closing.
- The exact words: "what you covered is no longer in this copy". Never "your document is anonymous".

## The data

```
One job: { pages: [{ width, height, rotation, covers: [{ x, y, width, height }] }] }, measured from 0 to 1 on the page as seen
```

## The screens

Top to bottom, on a phone. On a wide screen, the same with more space.

### Screen 1: Cover

![Cover](screens/en-1.svg)

- Heading: Page 1 of 2
- Image: Statement with two black bars
- Pick one: Cover (selected), Move, Find
- Small note: Drag over what you want to cover.
- Main button: Done

### Screen 2: Find

![Find](screens/en-2.svg)

- Heading: Cover on every page
- Field: Find → 4417 2210
- Row: Page 1 → 1 place
- Row: Page 2 → 1 place
- Main button: Cover both

### Screen 3: Before saving

![Before saving](screens/en-3.svg)

- Heading: What you covered is gone
- Row: We searched "4417 2210" → nothing
- Text: Look at each page once. Anything you didn't cover is still there.
- Main button: Save the copy
- Secondary button: Look again

## Hard cases

- A face in a photo: Cover it by hand. No face recognition needed.
- A reflection, a license plate or a screen in the background: A short reminder during review: "check the background too".
- A very long PDF: One page at a time, showing progress, so the phone's memory doesn't fill up.

## The final test

Do this: A made-up 2-page PDF with "Account 4417-2210" on both and an email on the first. Cover the account using Find and save.

You should see this: It must cover 2 places. In the copy, searching for 4417 finds nothing; the email, which wasn't covered, can still be seen.

## What to decide

- What do you cover most often? That goes first in the suggestions.

## Not in the first version

- Keeping selectable text in the copy.
- Covering details in video or audio.

## Free building blocks that help

- [pdf.js](https://github.com/mozilla/pdf.js) (Apache-2.0): showing pages and finding text
- [pdf-lib](https://github.com/Hopding/pdf-lib) (MIT): creating the new PDF

This plan is free to use, change and share.
