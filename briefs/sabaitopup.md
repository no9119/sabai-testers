# Mission: a new customer on SABAI TOPUP (https://sabaitopup.com)

Read `AGENT_BRIEF.md` first: its tools, rules, budget and final report all apply. This file
adds what is specific to this site and wins where the two differ.

## The site
SABAI TOPUP is a live shop in Laos that sells game top-ups (Mobile Legends diamonds, Free Fire,
PUBG UC, Genshin crystals...), gift cards, PC keys and Steam gifts. Prices are in kip (ກີບ);
customers pay by scanning a LAO QR in the BCEL One banking app. The interface is written in Lao
on purpose: its customers are Lao. Game and pack names stay in English.

## Your goal as this persona
You want to top up a game. Get as far as a real customer would, without paying:
1. On the home page, find a game: by the search box, by the category chips, or by scrolling the grid.
2. Open it, pick a region when the game has several, fill the player ID with `123456789`
   (and a server when asked), and pick a pack. Look at each pack card: name, price, picture.
3. Type the WhatsApp number `020 5555 0000` and press the final button
   ("ຢືນຢັນ ແລະ ຮັບ QR" or "ສັ່ງຊື້"). Booking is switched off for this test run: the request
   fails and the screen notes say "blocked for this test run". That is expected, NOT a bug, and
   is where the purchase path ends. Note only what the page shows the customer when it fails.
4. With the actions left, try: the browser Back button from a game page (does the home page come
   back where you were, with the same filter and search?), the order lookup page ("ກວດອໍເດີ",
   any made-up code such as `SB12345678-ABCD`), the CD-Key search (search "Elden Ring") and the
   Steam Gift page.

## Never
- Never type a real phone number, e-mail, name, or any card or bank detail.
- Never try to get around the blocked booking, and never call the site's API directly.
- WhatsApp links are blocked hosts in this run: a tap on one only notes where it would go. Fine.

## What to report (on top of AGENT_BRIEF.md)
- Anything that stops or confuses a customer on the way to step 3, most severe first.
- Layout on this phone: cut text, overlaps, buttons under the bottom bar, sideways scrolling,
  pack cards whose picture crowds the price.
- Wrong or odd data: a price that looks wrong for its pack size, a bigger pack that is cheaper,
  the same game or pack listed twice, a game picture that does not load.
- Lao text is intended. Do not report each Lao label as untranslated; one minor note at most,
  only if a step cannot be understood from the page at all (icons, numbers, layout).
