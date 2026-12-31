I want you to build this with me. The full plan is below.

1. Read the whole plan before writing any code. Then tell me in a few lines what you'll do, and ask me only the questions under "What to decide", if there are any. Three at most.
2. Build the parts in order, one at a time. After each one, run its check and show me the result before going on.
3. Follow the rules as written. Don't add features the plan doesn't ask for.
4. Make it a simple web page that works on phone and computer, with large text and easy-to-tap buttons. If the plan asks for something else, follow the plan. If you can only give me text, give me complete files and tell me how to open them.
5. At the end, run the plan's test and tell me honestly what wasn't done or checked.

---

# Plan: Give your agent a copy, never your originals

## What it's for

For letting an AI agent sort your photos or invoices without a mistake touching the only ones you have.

## Parts

In the order they're best built. The ones marked optional can be left out.

### Part 1: Look at the folder

Counts the files and looks for links leading elsewhere, without changing anything.

Rules:
- The original folder is opened read-only.

Check: If a folder has a link to another, it flags the link and doesn't follow it.

### Part 2: Make the copy

Copies what's needed to a new folder, "for the agent".

Rules:
- Files with keys or passwords stay out, and it says which.

Check: The number of files copied matches the count.

### Part 3: A backup that really opens

Saves another copy on a USB stick and restores a sample to compare.

Rules:
- Compare the contents with a checksum, not just the size.

Check: 20 of 20 files match, or it doesn't say "Ready".

### Part 4: Three lists of rules

What it does alone, what it asks first and what it never does, as text to give the agent.

Check: "Never: delete permanently or leave this folder" is already there.

### Part 5: See what changed

Optional. Afterwards, compares the copy with the original: new, moved, changed and deleted. Needs: A backup that really opens.

Rules:
- Nothing goes back to the originals by itself.

Check: A renamed file shows as moved, not as deleted and new.

## What's always true

- It never writes, moves or deletes in the original folder.
- It doesn't say "Ready" if a link remains or the backup wasn't tested.

## The data

```
The job: { original, copy, backup, files: [{ path, checksum }], links: [], rules }
```

## The screens

Top to bottom, on a phone. On a wide screen, the same with more space.

### Screen 1: The folder

![The folder](screens/en-1.svg)

- Heading: 1,240 photos
- Row: To copy → 1,240
- Highlighted row: "trip" leads to another folder: not copied.
- Main button: Make the copy

### Screen 2: Ready

![Ready](screens/en-2.svg)

- Heading: Backup tested
- Row: Matching → 20 of 20
- Highlighted row: Unplug the USB stick.
- Row: Asks before → moving over 20
- Main button: Copy the rules

## Hard cases

- It doesn't fit on the disk: It works that out first and says how much more space is needed.

## The final test

Do this: A test folder with 30 files and one link, "trip", to another folder.

You should see this: 30 are copied, the link is flagged, and the originals keep the same checksums.

## What to decide

- Which system do you use (Windows, Mac or Linux)?

This plan is free to use, change and share.
