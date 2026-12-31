I want you to build this with me. The full plan is below.

1. Read the whole plan before writing any code. Then tell me in a few lines what you'll do, and ask me only the questions under "What to decide", if there are any. Three at most.
2. Build the parts in order, one at a time. After each one, run its check and show me the result before going on.
3. Follow the rules as written. Don't add features the plan doesn't ask for.
4. Make it a simple web page that works on phone and computer, with large text and easy-to-tap buttons. If the plan asks for something else, follow the plan. If you can only give me text, give me complete files and tell me how to open them.
5. At the end, run the plan's test and tell me honestly what wasn't done or checked.

---

# Plan: Turn a recording into text

## What it's for

For turning a meeting, a class or a voice note into text with the time of each line, without uploading the audio.

## Parts

In the order they're best built. The ones marked optional can be left out.

### Part 1: Open or record

An audio or video file, or the microphone right there.

Rules:
- Read the file in parts: an hour won't fit in memory at once.
- Recordings are saved every 2 seconds, in case the page closes.

Check: Close the page while recording and what was recorded is still there.

### Part 2: Write what's said

An open model listens on the device and text appears as it goes.

Rules:
- Cut at the pauses, in pieces under 30 seconds.
- Remove long silences before listening: that's where the model makes up sentences.
- If it repeats the same thing many times, cut and try again.

Check: It writes nothing during two minutes of silence.

### Part 3: Fix while listening

Tap each line, hear it and fix it in place.

Rules:
- Find and replace a word everywhere: proper names often come out wrong.

Check: Tapping a line plays what it says.

### Part 4: Who is speaking

Optional. The person adds names, line by line or in stretches. Needs: Fix while listening.

Rules:
- It doesn't guess who's speaking.

Check: Mark a stretch as "Ana" and it shows that way in Word.

### Part 5: Continue later

Optional. Progress and fixes are saved. Needs: Write what's said.

Check: Close it halfway and it picks up from there.

### Part 6: Save the text

Text with or without times, and Word.

Check: The Word file opens with each line and its time.

### Part 7: Subtitles

Optional. SRT and VTT files for a video. Needs: Fix while listening.

Rules:
- Two short lines at most per subtitle.

Check: The subtitles show on time in a video player.

### Part 8: Meeting decisions

Optional. A ready message to ask your AI chat for the decisions, with the time each one came from. Needs: Fix while listening.

Rules:
- The text only leaves the device if the person copies it.

Check: Each decision has a time that exists in the text.

## What's always true

- The audio never leaves the device.
- It asks you to check by listening: with noise or several voices it makes more mistakes.
- It reminds you to ask permission of the people you record.

## The data

```
One recording: { id, name, length, language, lines: [{ from, to, text, who }], doneUpTo }
```

## The screens

Top to bottom, on a phone. On a wide screen, the same with more space.

### Screen 1: Start

![Start](screens/en-1.svg)

- Heading: Turn your recording into text
- Main button: Choose a file
- Secondary button: Record now
- Pick one: Spanish (selected), English
- Small note: The first time it downloads about 55 MB.

### Screen 2: As it goes

![As it goes](screens/en-2.svg)

- Heading: 4 of 10 minutes
- Row: Good morning, everyone. → 0:03
- Row: Let's start with the order. → 0:07
- Secondary button: Pause

### Screen 3: Save

![Save](screens/en-3.svg)

- Heading: Your text is ready
- Pick one: Text (selected), Word, Subtitles
- Pick one: With times (selected), Without
- Main button: Save
- Secondary button: Copy

## Hard cases

- Two people talk at once: It catches one; the line is marked for checking.
- A modest phone: It runs slower than the audio: it says how long is left and lets you close it.

## The final test

Do this: A 10-minute recording with two long silences.

You should see this: The text reaches the end, there are no made-up sentences in the silences, and each line plays at the time shown.

## What to decide

- What language are your recordings in, and how long are they?

## Not in the first version

- Recognizing people by voice.

## Free building blocks that help

- [Whisper (base)](https://github.com/openai/whisper) (MIT): the listening model
- [ONNX Runtime Web](https://github.com/microsoft/onnxruntime) (MIT): running the model

This plan is free to use, change and share.
