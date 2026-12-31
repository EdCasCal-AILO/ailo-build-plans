I want you to build this with me. The full plan is below.

1. Read the whole plan before writing any code. Then tell me in a few lines what you'll do, and ask me only the questions under "What to decide", if there are any. Three at most.
2. Build the parts in order, one at a time. After each one, run its check and show me the result before going on.
3. Follow the rules as written. Don't add features the plan doesn't ask for.
4. Make it a simple web page that works on phone and computer, with large text and easy-to-tap buttons. If the plan asks for something else, follow the plan. If you can only give me text, give me complete files and tell me how to open them.
5. At the end, run the plan's test and tell me honestly what wasn't done or checked.

---

# Plan: Clean photos of what you sell

## What it's for

For removing a product photo's background and getting it ready for the store, without sending it to any service.

## Parts

In the order they're best built. The ones marked optional can be left out.

### Part 1: Open the photos

One or several, turned the right way.

Rules:
- Work on a copy of up to 3200 dots on the long side, without location or date.

Check: A 12-megapixel photo opens without crashing the page.

### Part 2: Remove the background

An open model, inside the browser, decides what's product and what's background.

Rules:
- Say how big it is before downloading, and keep it for next time.
- Work out the cut at a small size and apply it to the big photo.
- Check that the model's license allows commercial use.

Check: The gap in a mug's handle has no background.

### Part 3: Clean edges

Optional. Fits the cut to the real edge and removes the old background's color. Needs: Remove the background.

Check: A red mug on wood leaves no brown rim.

### Part 4: Fix by hand

Erase and restore, with a magnifier, two-finger zoom and undo.

Rules:
- What's painted by hand always wins over the model.
- If the model doesn't load, cut by hand.

Check: Erase a bit, undo, and it's back the same.

### Part 5: Background and shadow

Optional. White, colored or transparent, with a soft shadow. Needs: Remove the background.

Check: With a transparent background, the PNG has no white dots around it.

### Part 6: Sizes for each store

Centers the product with its margin and saves several sizes at once.

Rules:
- Each store's sizes change: check its help page and note the date.

Check: It comes out centered at 1200 × 1200.

### Part 7: Your recent photos

Optional. They stay on the device in case something needs fixing: 24 photos, 30 days. Needs: Fix by hand.

Check: Open yesterday's and keep fixing it.

## What's always true

- Photos never leave the device.
- It doesn't change the product's color or shape: buyers must get what they saw.

## The data

```
One photo: { id, original, cutout, painted, background, shadow, margin }
```

## The screens

Top to bottom, on a phone. On a wide screen, the same with more space.

### Screen 1: Choose

![Choose](screens/en-1.svg)

- Heading: Clean photos
- Image: Drop your photo here
- Main button: Choose photos
- Small note: The first time it downloads 34 MB.

### Screen 2: Fix

![Fix](screens/en-2.svg)

- Heading: Check the edges
- Image: The mug, with no background
- Pick one: Erase, Restore (selected)
- Main button: Done

### Screen 3: Save

![Save](screens/en-3.svg)

- Heading: Background and size
- Pick one: White (selected), Color, None
- Row: Square → 1200 × 1200
- Row: Landscape → 2700 × 2025
- Main button: Save both

## Hard cases

- Glass, hair or shiny jewelry: The hardest cases: say so and go straight to fixing by hand.
- The phone runs out of memory: Next time, use a smaller size.

## The final test

Do this: A red mug with a handle on a wooden table.

You should see this: The gap in the handle has no background, there's no brown rim, and it comes out centered at 1200 × 1200.

## What to decide

- Which stores do you sell in?

## Not in the first version

- Making up scenes or backgrounds with AI.

## Free building blocks that help

- [ONNX Runtime Web](https://github.com/microsoft/onnxruntime) (MIT): running the model
- [IS-Net (DIS)](https://github.com/xuebinqin/DIS) (Apache-2.0): the cutout model

This plan is free to use, change and share.
