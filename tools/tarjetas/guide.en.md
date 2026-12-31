# How we made it: Cards everyone signs

The [plan](plan.en.md) says what to build. This guide explains how ours works inside, so you or your AI can build one that holds up when 30 people sign it. It has no code, and our pictures are not included: yours come from your own photos or drawings.

## Start without a server

If everyone signs on the same phone or tablet, passed around at the party, you don't need a server, accounts, or a database. Build parts 1 to 4, 6, and 7 of the plan first and use it that way. Add the link only if people are far apart.

## The card

A card design has five parts:

1. **A vertical picture**, at least 1080 pixels wide. A photo taken straight from above or from the front works best: a cake, a cast, a suitcase, a ball.
2. **Where people can sign.** One rectangle, or several if the object has several areas, like balloons. Keep the rectangle a little inside the edge.
3. **Where the title goes**, its color, and its maximum length. Ours go from 24 to 40 letters.
4. **Five ink colors** that read well on that picture. Try them on its lightest and darkest spots.
5. **How many signatures fit.** Ours fit between 36 and 60, and 8 on the table with plates.

Measure every position on a 1080-unit sheet, not in screen pixels. Then the card looks the same on any phone, and the final image can be made larger without losing quality.

To make a second version of a card, change the picture and ink colors, not the positions. People can then switch versions with signatures already on it.

## The signature

- **Store the line, not a picture of it.** A stroke is a list of whole numbers: x, y, thickness, x, y, thickness. A sheet 1000 units wide is enough. It takes up little space and stays sharp at any size.
- **Make it feel like ink.** The faster the finger, the thinner the line. Smooth the points before drawing.
- **Use every point the phone gives.** Between two frames, a finger passes through several points. In the browser that is `getCoalescedEvents()`. Without it, quick signatures come out with sharp corners.
- **Stop the page from moving** on the signing area only, with `touch-action: none`.
- **Set limits:** ours are 200 strokes and 2,400 points per signature.
- **The eraser** cuts strokes in two. It does not paint over them, because the picture is underneath.
- **For someone who can't draw,** let them type their name and turn it into a drawing. Send the drawing, not the typed name.

## Finding a free spot

Before suggesting a spot, try several positions inside the rectangle, tilted a few degrees, and pick the one that overlaps the others least. The person can then move, rotate, and resize their signature. If someone else takes that spot in the meantime and the person hasn't moved theirs, look for another.

Offer each new person the least-used ink color so far. Otherwise almost everyone keeps the first one and the card ends up all one color.

## With a link: two links, never one

If each person signs from their own phone, you need a small server and a database with two tables: cards and signatures.

- **The link for signing** goes to everyone. Whoever has it can see the card and sign it.
- **The link for managing** stays with whoever made the card. It closes the card, removes a signature or deletes everything.

Both use at least 128 random bits, about 22 letters and numbers. Make them with the system's secure generator (`crypto.getRandomValues`), never from a counter, a date, or `Math.random`. Neither can be figured out from the other. Store only a fingerprint (SHA-256) of the managing link, so a leaked database doesn't give anyone control.

Put them after a `#` in the address. The browser does not send that part to the server, so it stays out of its logs. The page reads it and sends it in the body of the request.

We use an account instead of the second link, because our site already has accounts. With no accounts, use the second link and tell the person to keep it: whoever loses it can't get it back.

When the card is closed, share it with a third address that shows the finished card. Chat apps keep the preview they saw the first time, so an address that said "sign this card" would keep saying it.

## What the server stores

| About | What is stored |
|---|---|
| The card | Its design, what it says, when it was made, when it closes, how many reports it has |
| Each signature | The strokes, the color, the decorations, its position, and the time |
| Who signed | Nothing with a name. A fingerprint of a random key kept in their browser, different on each card, so they can remove their own |

It doesn't store names, emails, pictures, or addresses. Say so on the page, next to the sign button.

## What the server checks

Never trust incoming data, even if your own page sent it.

- **Use the server's clock.** After closing, no signature gets in. A closed card is never opened again, but anyone can still remove their own signature.
- **One signature per browser and card.** Let the database enforce it, with a rule that says that pair can't repeat.
- **Check and save in a single operation.** "Is it open, is there room, is that spot free?" and saving must happen together. If you check first and save later, two people signing at once can take the same spot.
- **Everything in range:** the design exists, the color exists, each number is a whole number within the sheet, the signature falls inside the rectangle and is neither the size of the whole card nor too small to see.
- **Size:** at most 60 KB per request. Count the size as you read.
- **The title:** no control characters, and within its length limit. Put it on the page as text, never as HTML.

## Limits against abuse

These are ours. A party shares one Wi-Fi network, so don't set the limit on signatures per connection too low.

| What | Limit |
|---|---|
| Cards a person can make | 10 a day, 60 kept |
| Signatures per card | 36 to 60, depending on the design |
| Signatures from the same connection | 60 an hour |
| Decorations per signature | 6 |

To count by connection without keeping addresses: mix the address with a random number that changes every day, and store only the fingerprint. Delete the number and the fingerprints after two days. Then nobody can figure out which address it was.

What this doesn't stop: someone with the link can clear their browser data and sign again. That is why whoever made the card can remove any signature.

## Reports

A link can end up in the wrong hands. Put a "Report this card" button on the page that counts at most one report per connection per day. Decide before publishing who will review the reports and how often. You should be able to hide a card in one step without deleting it, in case it was a mistake.

## When things are deleted

- One year after closing, or after 30 days if nobody signed.
- Right away, if whoever made it asks.
- Cleanup can run whenever someone makes a new card, so you don't need a separate process.

Show the date on the finished card and let people save the image.

## When the signal is bad

- An unfinished signature stays on that phone for a day.
- With no signal, it stays in place and is sent again after 2, 4 and 8 seconds, and as soon as the phone is back online.
- If the server replies "you already signed" after a connection drop, the first try went through: treat it as done.

## Try it before sending it

1. Sign quickly with a finger on a real phone. No sharp corners, and the page doesn't move.
2. Open the link inside a chat app, not only in the browser. Many people will see it there.
3. Sign from two phones at the same time. Both signatures are saved, in different spots.
4. Close the card on one phone while another is signing. The late signer is notified, and nothing is saved.
5. Change one letter of the link. It must say the card doesn't exist, with no other details.
6. Try to close the card with the signing link. It must not work.
7. Delete the card and check the database: neither the card nor its signatures should be there.

This guide is free to use, change and share.
