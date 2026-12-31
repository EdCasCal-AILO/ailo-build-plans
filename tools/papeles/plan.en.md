I want you to build this with me. The full plan is below.

1. Read the whole plan before writing any code. Then tell me in a few lines what you'll do, and ask me only the questions under "What to decide", if there are any. Three at most.
2. Build the parts in order, one at a time. After each one, run its check and show me the result before going on.
3. Follow the rules as written. Don't add features the plan doesn't ask for.
4. Make it a simple web page that works on phone and computer, with large text and easy-to-tap buttons. If the plan asks for something else, follow the plan. If you can only give me text, give me complete files and tell me how to open them.
5. At the end, run the plan's test and tell me honestly what wasn't done or checked.

---

# Plan: Scan your papers

## What it's for

For turning photos of papers into one straight, clean, light PDF.

## Parts

In the order they're best built. The ones marked optional can be left out.

### Part 1: Take the photos

With the camera, one after another, or with photos already on the device.

Rules:
- Without camera permission, the button opens the phone's own camera.

Check: Take 5 pages in a row without leaving the camera.

### Part 2: Find the sheet

Finds the four corners and lets you fix them with a finger, using a magnifier.

Rules:
- If it isn't sure, it keeps the whole photo and asks you to mark them. It never crops when unsure.

Check: A white sheet on a white table isn't cropped: it asks for the corners.

### Part 3: Straighten and clean

The sheet comes out flat, with a white background and clear text.

Rules:
- Four looks: color, gray, black and white, and photo.
- It removes shadows without erasing stamps or light pencil.

Check: A page with a shadow across it is fully readable.

### Part 4: Arrange the pages

Optional. Move, rotate, remove and undo. Needs: Straighten and clean.

Rules:
- Each change keeps the previous list: undoing means going back to it.

Check: Remove page 2, undo, and it returns to its place.

### Part 5: Add other PDFs

Optional. Pages from a PDF go in as they are, with their text. Needs: Arrange the pages.

Check: A 2-page PDF and one photo make 3 pages.

### Part 6: Continue later

Optional. Unfinished work waits: 3 jobs, 30 days. Needs: Arrange the pages.

Check: Close the page and the sheets are still there.

### Part 7: One single PDF

Letter or A4 size, with a size limit if you want.

Rules:
- Black and white is stored at one bit per dot: a page takes up very little space.
- If it goes over the limit, say so and give the smallest one.

Check: Five black-and-white pages are under 1 MB.

## What's always true

- Papers never leave the device.
- Better a whole photo than a cut-off letter.

## The data

```
One page: { id, photo, corners: [4 points from 0 to 1], look, rotation }
```

## The screens

Top to bottom, on a phone. On a wide screen, the same with more space.

### Screen 1: The camera

![The camera](screens/en-1.svg)

- Heading: Fit the sheet in the frame
- Image: The sheet, with its edge outlined
- Row: So far → 2 pages
- Main button: Capture
- Secondary button: Choose photos

### Screen 2: The corners

![The corners](screens/en-2.svg)

- Heading: Is the edge right?
- Image: Four corners you can move
- Pick one: Color, Gray, B&W (selected)
- Main button: Done

### Screen 3: The PDF

![The PDF](screens/en-3.svg)

- Heading: 5 pages
- Image: The five pages, in order
- Row: Size → 0.4 MB
- Main button: Save the PDF
- Secondary button: Add another

## Hard cases

- A folded or creased sheet: The edge is straightened; light creases vanish in black and white.
- Many pages on a modest phone: Process one at a time, and keep only thumbnails on screen.

## The final test

Do this: Photograph a tilted sheet on a dark table and another with a shadow. Save both in black and white.

You should see this: The PDF has 2 straight pages, no table showing, and all the text is readable.

## Not in the first version

- Turning the writing into searchable text.

## Free building blocks that help

- [pdf-lib](https://github.com/Hopding/pdf-lib) (MIT): building the PDF

This plan is free to use, change and share.
