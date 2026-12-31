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
- Several files at once are joined in the order they arrive. Limit: 200 pages.
- If something is covered and not saved, warn before leaving: nothing is kept here.

Check: A 20-page PDF opens and scrolls smoothly.

### Part 2: Cover with a finger

Dragging makes a black rectangle. It can be moved, resized and removed.

Rules:
- Tapping a word covers all of it, with a little margin, so no letter shows. On a photo, or where there is no word, it says to drag instead.
- Always solid black. Blurred or pixelated text can sometimes be recovered.
- In "Cover", one finger draws and two move and zoom the page. In "Move", one finger moves the page, not the box.
- Tap a box to choose it: drag it, stretch it by its corners or remove it. There is undo and redo.
- It works from the keyboard too: Enter adds a box, the arrows move it and Delete removes it.

Check: Cover a word on a rotated page and it stays in place.

### Part 3: Find and cover everywhere

Optional. Type a name or a number and it gets covered on every page. Needs: Cover with a finger.

Rules:
- Ignores case, accents, spaces and hyphens: "4417 2210" also finds "4417-2210".
- Ignoring spaces gives false matches: "art" is in "bar table". A name that crosses a space only counts if it begins and ends where the words do.
- It says how many places there are and shows each one, on the page and in a list, with the words beside it. Any of them can be left out.
- A PDF library gives the width of a line, not of each letter. To cover exactly "4417", go through the drawing instructions and add up the width of each letter. What is typed in form fields counts too.
- A number split across two lines gets one box on each.
- A photo or a scanned page has no text to search: say so, and cover it by hand.

Check: A number that appears on two pages is covered on both.

### Part 4: Suggest what to cover

Optional. Suggests emails, phone numbers, long numbers and QR codes. Needs: Find and cover everywhere.

Rules:
- It only suggests. The person accepts each one.
- It never says "that's everything": it says "check every page".
- Accounts go first, then emails, phones and codes. Anything repeated appears once and shows how many places it is in.
- A long number has 6 digits or more. Dates, years and amounts do not count.
- Not every browser has a QR reader. Finding its three corner squares is enough: there is no need to read it.

Check: On the test page it suggests the email and the account, and covers nothing by itself.

### Part 5: Remove it for real

Each page is redrawn as an image with the black already painted in, and a new file is built from those images.

Rules:
- Every page goes through this, even untouched ones: a PDF can carry the same text hidden somewhere else.
- Paint the black on whole pixels, always outwards, before saving the image. Half a pixel lets the edge of a letter show.
- The new file carries no author, date, location, comments, attachments or form fields. PDF libraries add their own name and the date by themselves: turn that off.
- Warn before saving: text can no longer be selected in the copy.

Check: In the new PDF, searching for or copying the covered number finds nothing.

### Part 6: Check before saving

The tool opens its own copy and checks that what was covered is gone.

Rules:
- Searching the text is not enough: in a copy made of images it never appears. Also check that every box is black in the copy, and that there is no text, notes or document data.
- If it finds anything, it won't save and says on which page.
- If a covered number or email can still be seen on another page, or was only half covered, it says so and offers to cover it there.
- It asks the person to look at each page once, because anything not covered is still there.

Check: Skip the previous step on purpose and the tool refuses to save.

### Part 7: Save or share

A new copy, as PDF or image, with the phone's share button.

Rules:
- The file gets a new name ("covered-document"): the original one sometimes contains the person's name.
- Pages print sharp: 200 dots per inch.
- The starting format is PDF, or image when there are only photos. If several pages are saved as images, they come out as one file per page in a .zip.
- Photos keep their size, up to 3600 pixels on the long side.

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
- Small note: Drag over what you want to cover. Two fingers move the page.
- Main button: Done

### Screen 2: Find

![Find](screens/en-2.svg)

- Heading: Cover on every page
- Field: Find → 4417 2210
- Row: Page 1: Account 4417-2210 → cover
- Row: Page 2: Account 4417-2210 → cover
- Main button: Cover both

### Screen 3: Before saving

![Before saving](screens/en-3.svg)

- Heading: What you covered is no longer in this copy
- Row: We searched "4417 2210" → nothing
- Text: Look at each page once. Anything you didn't cover is still there.
- Main button: Save the copy
- Secondary button: Keep covering

## Hard cases

- A face in a photo: Cover it by hand. No face recognition needed.
- A reflection, a license plate or a screen in the background: A short reminder during review: "check the background too".
- A PDF its author protected against changes: If it opens, it can be covered: the copy is a new file. If it asks for a password, you need to know it.
- A very long PDF: One page at a time, showing progress, so the phone's memory doesn't fill up.

## The final test

Do this: A made-up 2-page PDF with "Account 4417-2210" on both and an email on the first. Cover the account using Find and save.

You should see this: It must cover 2 places. In the copy, searching for 4417 finds nothing; the email, which wasn't covered, can still be seen.

## What to decide

- What do you cover most often? If it is always the same, like your name or address, it can always be suggested. If many people will use it, keep the order above.

## Not in the first version

- Keeping selectable text in the copy.
- Covering details in video or audio.

## Free building blocks that help

- [pdf.js](https://github.com/mozilla/pdf.js) (Apache-2.0): showing pages and finding text
- [pdf-lib](https://github.com/Hopding/pdf-lib) (MIT): creating the new PDF

This plan is free to use, change and share.
