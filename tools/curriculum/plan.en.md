I want you to build this with me. The full plan is below.

1. Read the whole plan before writing any code. Then tell me in a few lines what you'll do, and ask me only the questions under "What to decide", if there are any. Three at most.
2. Build the parts in order, one at a time. After each one, run its check and show me the result before going on.
3. Follow the rules as written. Don't add features the plan doesn't ask for.
4. Make it a simple web page that works on phone and computer, with large text and easy-to-tap buttons. If the plan asks for something else, follow the plan. If you can only give me text, give me complete files and tell me how to open them.
5. At the end, run the plan's test and tell me honestly what wasn't done or checked.

---

# Plan: Make your resume

## What it's for

For building a clear resume and saving it as a PDF, with no surprise charge at the end.

## Parts

In the order they're best built. The ones marked optional can be left out.

### Part 1: Fill it in by parts

Who you are, experience, education, skills and languages.

Rules:
- Dates are written the way people say them: "Mar 2022 to now".
- Empty parts don't show on the page.

Check: With two jobs and one degree there's already a complete page.

### Part 2: See the page

The page shows as you write.

Check: A change to the name shows right away.

### Part 3: Reorder and hide

Optional. Sections and jobs move with a finger or the arrow keys. Needs: Fill it in by parts.

Rules:
- Hiding doesn't delete: it's for adapting each version.

Check: Hide a job and it comes back complete when shown.

### Part 4: Several designs

Optional. Four styles with the same details. Needs: See the page.

Rules:
- The photo is optional and starts turned off.

Check: Changing the design loses nothing.

### Part 5: Bring in an old one

Optional. Reads a PDF or Word file and puts each thing in its section. Needs: Fill it in by parts.

Rules:
- What it can't place is kept apart, word for word, and the person decides.

Check: Not one line of the old resume is lost.

### Part 6: Several versions

Optional. One per job, copied from another. Needs: Fill it in by parts.

Check: Change a copy and the first stays the same.

### Part 7: The PDF

Real text that can be copied and reads in order, in Letter or A4.

Rules:
- No tables or text in images, because of the software that filters resumes.
- A job isn't split if it fits whole on the next page, and a heading never ends up alone at the bottom.
- If two lines spill onto another page, it tightens a little.

Check: Copy all the PDF's text and it comes out complete and in order.

### Part 8: In Word too

Optional. The same content in one column, for those who ask for it. Needs: The PDF.

Check: The Word file opens and can be edited.

## What's always true

- It doesn't make up achievements, dates or numbers.
- Everything stays in the browser.

## The data

```
One version: { name, details, sections: [{ type, title, hidden, entries: [{ what, where, from, to, points }] }], design, paper }
```

## The screens

Top to bottom, on a phone. On a wide screen, the same with more space.

### Screen 1: Write

![Write](screens/en-1.svg)

- Heading: Experience
- Field: Job → Store manager
- Field: Where → Sol Market
- Field: When → Mar 2022 to now
- Secondary button: Add another job
- Main button: On to education

### Screen 2: The page

![The page](screens/en-2.svg)

- Heading: Your page
- Image: The resume, as it will look
- Pick one: Clean (selected), Classic, Color
- Main button: Save the PDF

### Screen 3: Versions

![Versions](screens/en-3.svg)

- Heading: Your versions
- Row: Store → today
- Row: Office → Dec 12
- Secondary button: Copy one
- Main button: Make another

## Hard cases

- A very long name: It shrinks before it wraps.
- A gap between jobs: It doesn't point it out or ask for a reason.

## The final test

Do this: Fill in two jobs and one degree, save the PDF and paste all its text into a document.

You should see this: The text comes out complete, in the same order as the page.

## What to decide

- What kind of job is the first version for?

## Not in the first version

- Writing achievements for the person.

## Free building blocks that help

- [pdf-lib](https://github.com/Hopding/pdf-lib) (MIT): building the PDF
- [pdf.js](https://github.com/mozilla/pdf.js) (Apache-2.0): reading an old one

This plan is free to use, change and share.
