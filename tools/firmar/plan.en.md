I want you to build this with me. The full plan is below.

1. Read the whole plan before writing any code. Then tell me in a few lines what you'll do, and ask me only the questions under "What to decide", if there are any. Three at most.
2. Build the parts in order, one at a time. After each one, run its check and show me the result before going on.
3. Follow the rules as written. Don't add features the plan doesn't ask for.
4. Make it a simple web page that works on phone and computer, with large text and easy-to-tap buttons. If the plan asks for something else, follow the plan. If you can only give me text, give me complete files and tell me how to open them.
5. At the end, run the plan's test and tell me honestly what wasn't done or checked.

---

# Plan: Sign a PDF

## What it's for

For signing, filling in and dating a document without printing it or uploading it anywhere.

## Parts

In the order they're best built. The ones marked optional can be left out.

### Part 1: Open the document

A PDF or a photo of a paper, with every page, zoom and two-finger gestures.

Rules:
- Rotated pages show the right way up.
- A PDF with a password asks for it, and isn't stored.

Check: A 3-page PDF with one rotated page shows complete and upright.

### Part 2: Make the signature

Draw it with a finger or mouse, or take it from a photo with a transparent background.

Rules:
- The line is smooth and gets cropped to the drawing.
- Initials too. Both can be kept on the device if the person wants.

Check: A signature placed over text lets the text show through.

### Part 3: Put it in place

Signature, initials, date, text and marks wherever you tap. Move, resize, rotate and remove them.

Rules:
- Store positions as a share of the page, from 0 to 1, not in screen pixels: that way they land the same at any zoom.
- Undo and redo.

Check: Place it at double zoom and it lands on the same spot in the PDF.

### Part 4: Fill in forms

Optional. The PDF's own fields are filled in place and remain fields. Needs: Open the document.

Rules:
- A button takes you to the next empty field.

Check: A form filled in here reads the same in another program.

### Part 5: Suggest where things go

Optional. Looks for lines, small boxes and words like "Signature" or "Date" and suggests the spot. Needs: Put it in place.

Rules:
- They're suggestions. Anything can always go anywhere.

Check: On a page with "Signature: ____" it suggests the spot on the line.

### Part 6: Add more pages

Optional. Add another PDF or a photo of a paper, straightened and cleaned. Needs: Open the document.

Check: Add a photo and it becomes one more page of the same size.

### Part 7: Continue later

Optional. Unfinished work waits in the browser. Needs: Put it in place.

Rules:
- Up to 3 documents and 30 days. Deleted on saving.

Check: Close the page halfway, open it, and it's as you left it.

### Part 8: Save and share

A new PDF, with the original untouched. On a phone, sharing comes first.

Check: The PDF opens in another program with the signature in place.

## What's always true

- The document and the signature never leave the device.
- It's a drawn signature, not a digital certificate, and the page says so.

## The data

```
One mark: { type: "signature" | "initials" | "date" | "text", page, x, y, width, rotation, value }
```

## The screens

Top to bottom, on a phone. On a wide screen, the same with more space.

### Screen 1: Open

![Open](screens/en-1.svg)

- Heading: Sign a PDF
- Image: Drop your document here
- Main button: Choose a PDF
- Secondary button: Photo of a paper
- Small note: It isn't uploaded anywhere.

### Screen 2: Sign

![Sign](screens/en-2.svg)

- Heading: Contract, page 2 of 3
- Image: The page, with the signature on its line
- Pick one: Signature (selected), Date, Text
- Main button: Go to the next spot

### Screen 3: Done

![Done](screens/en-3.svg)

- Heading: Your PDF is ready
- Row: Signatures → 1
- Row: Fields filled → 4 of 4
- Main button: Share
- Secondary button: Save

## Hard cases

- The phone's keyboard covers the field: The page scrolls up by itself and the writing bar sits above the keyboard.
- Characters missing from the font: Draw them as an image, so no empty boxes appear.

## The final test

Do this: Sign page 2 of a 3-page PDF, put the date beside it, and save.

You should see this: In another program, the signature and the date are in the same place and the other two pages haven't changed.

## Not in the first version

- Signing with a digital certificate.
- Sending the document to someone else to sign.

## Free building blocks that help

- [pdf.js](https://github.com/mozilla/pdf.js) (Apache-2.0): showing the pages
- [pdf-lib](https://github.com/Hopding/pdf-lib) (MIT): writing the PDF

This plan is free to use, change and share.
