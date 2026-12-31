I want you to build this with me. The full plan is below.

1. Read the whole plan before writing any code. Then tell me in a few lines what you'll do, and ask me only the questions under "What to decide", if there are any. Three at most.
2. Build the parts in order, one at a time. After each one, run its check and show me the result before going on.
3. Follow the rules as written. Don't add features the plan doesn't ask for.
4. Make it a simple web page that works on phone and computer, with large text and easy-to-tap buttons. If the plan asks for something else, follow the plan. If you can only give me text, give me complete files and tell me how to open them.
5. At the end, run the plan's test and tell me honestly what wasn't done or checked.

---

# Plan: Convert files

## What it's for

For turning photos, documents, spreadsheets, audio and video into another format, or making them smaller, without uploading them.

## Parts

In the order they're best built. The ones marked optional can be left out.

### Part 1: Choose the files

One or several at once, with the button or by dropping them in.

Rules:
- Work out what each file is from its contents, not its name.
- Offer only formats it can really produce; the three most requested go first.

Check: A PNG named "photo.jpg" is recognized as a PNG.

### Part 2: Photos

Between JPG, PNG and WebP, keeping rotation and size.

Rules:
- A transparent background turned into JPG becomes white, not black.

Check: A photo taken sideways comes out upright.

### Part 3: Photos into one PDF

Optional. Several photos in one PDF, one per page, in the order you choose. Needs: Photos.

Check: Three photos make a 3-page PDF in that order.

### Part 4: Make it smaller

Optional. Pick a limit (25, 10, 5, 2 or 1 MB) and it finds the best quality that fits. Needs: Photos.

Rules:
- If it won't fit, say so and give the lightest one.
- If the result would be heavier, hand back the original.

Check: It shows the size before and after.

### Part 5: Documents to PDF

Optional. Word, text and similar files come out as they look on paper. Needs: Choose the files.

Rules:
- This is the longest part to build. Start with Word (.docx): text, lists, tables and images.
- Anything that can't be matched is pointed out.

Check: A 2-page Word letter comes out in 2 pages, with its lists and its table.

### Part 6: Spreadsheets

Optional. From Excel to CSV and back, and to PDF. Needs: Choose the files.

Rules:
- Dates and leading zeros ("007") aren't lost.

Check: A sheet with "007" keeps it on the way there and back.

### Part 7: Audio and video

Optional. Take the audio out of a video, and convert between the formats the browser can produce. Needs: Choose the files.

Rules:
- Say how long it may take before starting, and allow canceling.

Check: A 1-minute video gives its audio with the same length.

### Part 8: View and save

Each result can be seen before saving, under the original's name.

Rules:
- Several files are saved together in a .zip.
- If one fails, it says which and why, and continues with the rest.

Check: With one damaged file among three, the other two come out fine.

## What's always true

- Files never leave the device.
- The screen doesn't freeze: heavy work runs separately and shows progress.
- It never just renames the file's ending.

## The data

```
It stores nothing. While open: { file, type, target, state, before, after }
```

## The screens

Top to bottom, on a phone. On a wide screen, the same with more space.

### Screen 1: Choose

![Choose](screens/en-1.svg)

- Heading: Convert your files
- Image: Drop your files here
- Main button: Choose files
- Small note: They stay on your device.

### Screen 2: Which format

![Which format](screens/en-2.svg)

- Heading: 3 photos
- Pick one: JPG (selected), PNG, PDF
- Pick one: Same (selected), 5 MB, 1 MB
- Main button: Convert

### Screen 3: Ready

![Ready](screens/en-3.svg)

- Heading: Ready
- Row: beach.jpg → 4.1 to 0.9 MB
- Row: table.jpg → 3.2 to 0.8 MB
- Highlighted row: signature.png: damaged
- Main button: Save all

## Hard cases

- HEIC photos from an iPhone: It depends on what the browser can read; if it can't, say so before starting.
- A huge file: Work in parts and allow canceling.

## The final test

Do this: Convert three photos to JPG, one taken sideways and one with a transparent background.

You should see this: All three open, are upright, the transparent background is white, and the size before and after is shown.

## What to decide

- Which two formats do you really use? With only those, the tool is much easier to build.

## Not in the first version

- Converting from a link or from the cloud.

## Free building blocks that help

- [pdf-lib](https://github.com/Hopding/pdf-lib) (MIT): building PDFs
- [pdf.js](https://github.com/mozilla/pdf.js) (Apache-2.0): reading PDFs

This plan is free to use, change and share.
