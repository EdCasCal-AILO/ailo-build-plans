I want you to build this with me. The full plan is below.

1. Read the whole plan before writing any code. Then tell me in a few lines what you'll do, and ask me only the questions under "What to decide", if there are any. Three at most.
2. Build the parts in order, one at a time. After each one, run its check and show me the result before going on.
3. Follow the rules as written. Don't add features the plan doesn't ask for.
4. Make it a simple web page that works on phone and computer, with large text and easy-to-tap buttons. If the plan asks for something else, follow the plan. If you can only give me text, give me complete files and tell me how to open them.
5. At the end, run the plan's test and tell me honestly what wasn't done or checked.

---

# Plan: Cards everyone signs

## What it's for

For celebrating or saying goodbye to someone with a card hand-signed by several people.

## Parts

In the order they're best built. The ones marked optional can be left out.

### Part 1: Make the card

A design or a photo, with the title written on it.

Rules:
- The title fits its space and doesn't leave a small word alone at the end of a line.

Check: A 30-letter title and a 5-letter one both look good.

### Part 2: Sign

With a finger, stylus or mouse. Several colors, three widths, eraser and undo.

Rules:
- The page doesn't move while signing, and the line is smooth.
- Store the strokes, not an image: that way they're sharp at any size.

Check: A quick signature comes out with no spikes or gaps.

### Part 3: Place it

Move it, turn it and resize it. It suggests a free spot.

Rules:
- Everyone can only touch their own.

Check: The fifth signature doesn't land on the others.

### Part 4: Decorations

Optional. A few drawings that match the card. Needs: Place it.

Check: A decoration goes away with its signature.

### Part 5: Send a link

Optional. Each person signs from their own phone, with no account. Needs: Place it.

Rules:
- This part needs a server and a small database. Ask the AI what it costs before starting.
- The link for signing and the link for managing are different and can't be guessed.
- Say what is stored and for how long, and let whoever made it delete it.

Check: Two people sign at the same time and both signatures stay.

### Part 6: Don't lose your work

Optional. A half-done signature waits for a day on the phone. Needs: Sign.

Check: Close the page by accident and the drawing is still there.

### Part 7: Close it and save it

Nobody else can sign, and there's a sharp image to send.

Check: The image matches the screen.

## What's always true

- Nobody needs an account to sign.
- Whoever made the card can remove a signature.

## The data

```
One card: { design, title, closed, signatures: [{ who, strokes: [{ color, width, points }], x, y, rotation, size }] }
```

## The screens

Top to bottom, on a phone. On a wide screen, the same with more space.

### Screen 1: Make it

![Make it](screens/en-1.svg)

- Heading: Choose a card
- Image: A cake with your title on it
- Field: It says → Happy birthday, Vera
- Pick one: Cake (selected), Table, Photo
- Main button: Continue

### Screen 2: Sign

![Sign](screens/en-2.svg)

- Heading: Sign with your finger
- Image: Your signature
- Pick one: Blue (selected), Red, Green
- Secondary button: Undo
- Main button: Put it on the card

### Screen 3: The final card

![The final card](screens/en-3.svg)

- Heading: 3 signatures
- Image: The card with every signature
- Main button: Share
- Secondary button: Close the card

## Hard cases

- Someone writes something they shouldn't: Whoever made the card removes it before closing.
- Someone can't draw: They type their name and it comes out in handwriting.

## The final test

Do this: 3 people sign, you remove one signature and close the card.

You should see this: 2 signatures remain, nobody can sign anymore, and the saved image looks the same.

## What to decide

- Will everyone sign on one phone, or each on their own? The second needs a server.

## Not in the first version

- Printing and mailing.

This plan is free to use, change and share.
