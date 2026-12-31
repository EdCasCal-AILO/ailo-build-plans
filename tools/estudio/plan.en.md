I want you to build this with me. The full plan is below.

1. Read the whole plan before writing any code. Then tell me in a few lines what you'll do, and ask me only the questions under "What to decide", if there are any. Three at most.
2. Build the parts in order, one at a time. After each one, run its check and show me the result before going on.
3. Follow the rules as written. Don't add features the plan doesn't ask for.
4. Make it a simple web page that works on phone and computer, with large text and easy-to-tap buttons. If the plan asks for something else, follow the plan. If you can only give me text, give me complete files and tell me how to open them.
5. At the end, run the plan's test and tell me honestly what wasn't done or checked.

---

# Plan: Make a short video

## What it's for

For announcing something or congratulating someone with a video a few seconds long, made from your words and photos.

## Parts

In the order they're best built. The ones marked optional can be left out.

### Part 1: Your words and photos

Up to five short lines, with a photo for each if you have one.

Rules:
- Each line warns when it's too long to read in time.

Check: Three lines and two photos already make a video.

### Part 2: Set it in motion

Each line over its photo, with gentle motion, for 10 to 30 seconds.

Rules:
- Draw every frame from its exact second: that way the saved video matches what was seen.
- Text doesn't cover the important part of the photo and is readable over any background.

Check: Watch it twice and it's identical.

### Part 3: Vertical, square or horizontal

Optional. The same story adapts to each shape. Needs: Set it in motion.

Rules:
- In vertical, text stays clear of the buttons social apps add.

Check: Change the shape and no line is cut off.

### Part 4: Colors and lettering

Optional. A few combinations that always read well, or the colors of your photos. Needs: Set it in motion.

Check: Any combination is readable on a phone in sunlight.

### Part 5: Templates

Optional. Ready-made videos (birthday, sale, invitation) where you only change the words. Needs: Set it in motion.

Rules:
- Each template is a data file, not new code.

Check: A template can be changed in under a minute.

### Part 6: Music

Optional. Whatever you pick from your own files, with scene changes landing on the beat. Needs: Set it in motion.

Rules:
- Only your own music, or music you have permission for.

Check: The music ends with the video, with no abrupt cut.

### Part 7: Your voice and subtitles

Optional. Record over it, the music lowers automatically, and subtitles appear. Needs: Set it in motion.

Check: Subtitles never overlap the lines.

### Part 8: Save the video

An MP4 on the device, with visible progress.

Rules:
- If the browser can't make MP4, say which format comes out and where it opens.

Check: The file opens outside the browser and has the same length.

## What's always true

- Photos and video never leave the device.
- Anyone who asked for less motion gets the preview paused.

## The data

```
One video: { shape, seconds, scenes: [{ text, photo, focus }], colors, font, music, voice }
```

## The screens

Top to bottom, on a phone. On a wide screen, the same with more space.

### Screen 1: Tell it

![Tell it](screens/en-1.svg)

- Heading: What do you want to say?
- Field: Line 1 → We open Saturday
- Field: Line 2 → Fresh bread
- Secondary button: Add a photo
- Main button: See the video

### Screen 2: Watch

![Watch](screens/en-2.svg)

- Heading: 15 seconds
- Image: "We open Saturday" over your photo
- Pick one: Vertical (selected), Square, Wide
- Secondary button: Change colors
- Main button: Save the video

### Screen 3: Save

![Save](screens/en-3.svg)

- Heading: Making your video
- Bars with these values: 100,100,100,40
- Small note: A few seconds left.
- Secondary button: Cancel

## Hard cases

- A vertical photo in a wide video: Show it whole, with a color panel beside it for the text.
- A very long line: It shrinks down to a limit, then asks for a shorter one.

## The final test

Do this: Two photos and three lines, vertical, 15 seconds.

You should see this: The file opens outside the browser, lasts 15 seconds, and all three lines are readable.

## What to decide

- What will you announce first? The first template comes from that.

## Not in the first version

- Generating images or voices with AI.
- Posting to social media.

This plan is free to use, change and share.
