# Showing it to Milan

Twenty minutes. Read this once beforehand; do not read it to him.

The app is live at **https://jinaynandu.github.io/kirana/**

---

## Before he arrives — 5 minutes

**Put both links on his phone**, not yours. The first thing he does
should be tapping his own bookmark, not watching you type a URL.

| | |
|---|---|
| **Shop** | `jinaynandu.github.io/kirana/` |
| **Store** | `jinaynandu.github.io/kirana/?store` |

The Store code is **not written here and must never be.** This
repository is public, and a code committed to it is a key left in the
lock — including in the history, where deleting it later does not
help. You know it; tell Milan out loud.

Then:

1. Open the Shop link. **Settings → Clear all data** (it asks twice).
   The basket has test items in it and a saved address in somebody
   else's name.
2. Check it loads and the Diwali band is showing.
3. Open the Store link, type the code, confirm the board opens.
4. If the shop says **Ordering is offline right now**, the free
   Supabase project has been paused after a week unused: supabase.com
   -> the project -> **Restore**, then reload. Allow a few minutes.
5. Tap **Products**. If it says a setup step is missing, run
   `db/products.sql` in Supabase -> SQL Editor first. Until then he
   cannot change a single price.

⚠️ **Clear data FIRST, then open the Store link.** Clearing wipes all
of this phone's local storage, the Store unlock among it. Do it the
other way round and you will be typing the code again in front of
him. It is not fatal — typing the code is all it takes to get back
in — but it is a fumble you do not need.

### Two devices now work, and that is the better demo

**Use two if you can**: the Shop link on his phone, the Store link on
yours. He places an order on his own phone and watches it appear on
yours. That is the whole product in one gesture, and it is far more
convincing than switching tabs.

This used to be impossible — the board only ever showed orders placed
on that same device. Typing the Store code now tells the *database*,
not just the screen, that this device is the shop, so any phone that
knows the code sees every order. One phone and two tabs still works
if you only have one.

---

## 1. "This is your shop" — 2 minutes

Open the Shop link and hand him the phone. Say almost nothing. Let
him scroll.

What he should notice without being told:

- **His name across the top**, his locality, and the green **PURE VEG**
  mark beside it.
- **Free delivery on all orders** — and the next window, with
  *"goes out in about 8 hours"* rather than a countdown to a cut-off.
- **Happy Diwali**, with sweets, dry fruit, diyas and agarbatti.
- Ten aisles, each one a photograph of a packet he actually sells.

If he says nothing, ask: *"Does this look like your shop?"* That is
the only question that matters in the first two minutes.

## 2. Let him order — 5 minutes

**Do not demo this. Hand him the phone and let him do it.** A
shopkeeper who has placed one order understands the whole thing; a
shopkeeper who has watched ten screens understands none of it.

Steer him only this far:

1. **Tap "Buy 2, get 1 free" and add three Lay's.** Watch his face at
   the third tap — the tile says **1 free** and the basket line reads
   `3 × ₹20`, **₹40**, with ₹60 struck through.
2. **Cart.** The Offer line takes ₹20 off. Point out that 160 minus 45
   is 115 — the column adds up, which is what a customer checking
   their own bill wants to be able to do.
3. **Coupon `1626`** if he asks about discounts. 5% off.
4. **Choose a delivery time.** Three windows today, three tomorrow.
   *This is the pitch.* Say it plainly: **Blinkit cannot promise a
   window, and you can.**
5. **Address, then Place order.** Let him type his own address.
6. **Pay by UPI → "I have paid".** Do this one yourself if he does
   not. It is worth four sentences — see below.

### What "I have paid" does, and why he should like it

Tapping it does **not** mark the order paid. The app cannot see a UPI
payment; there is no way for a static page to be told the money
arrived. So it records what it actually knows — *the customer says
they have paid* — and tells them to **show the payment screenshot to
the delivery partner.**

On his board the money stays in **"to collect"**, the order wears a
**"Paid by UPI · to be verified"** flag, and an amber line under the
day's total says how much of it is claimed: *"₹386 paid by UPI, to be
verified on delivery"*. Nothing is settled until somebody looks.

Say this out loud, because it is the opposite of what he expects
software to do: **the app will never tell him he has been paid when
he has not.** A shopkeeper has been burned by a screenshot before.

## 3. The counter — 5 minutes

Switch to the Store view. His order is sitting there. Walk him
through it in his own words:

- **The board** — money to collect today, and what is waiting:
  *1 to accept*.
- **Open the window** → his order → **the picking list**. This is the
  screen he will actually hold while walking his own shelves. If the
  customer tapped "I have paid", it says here: *"Customer says they
  paid by UPI. Ask to see the screenshot."*
- **Accepted and delivery scheduled.** One tap, and it matters: it
  tells the customer a person has seen the order and it is being
  filled. Before, they heard nothing back until it was already out.
- **Delivered and payment received / verified.** The second and last
  tap. It closes both halves at once, because at a doorstep handing
  the bag over and being paid for it are one moment. For a UPI order
  this is the moment somebody looks at the screenshot -- until then
  the order reads *Paid by UPI, to be verified on delivery*, never
  just "paid".
- **Mark unpaid | Verified**, side by side on a delivered order, the
  current one lit. Delivering lights Verified by itself. If the
  screenshot turns out to be nothing, **Mark unpaid** puts the money
  back into "to collect" and takes the customer's claim off the
  order, so it stops saying "paid by UPI".
- **Two taps, and that is the whole lifecycle.** Say so. There were
  five until he said it was confusing, and he was right -- packing
  and loading are things he does between those two moments, not
  things the app needs him to report.
- **Every status is there, all the time** -- Placed (where every new
  order starts, already lit), Accepted and delivery scheduled,
  Delivered and payment received / verified, Nobody home, Cancelled
  -- and any of them can be set at
  any moment. Tomorrow's order can be marked delivered today, and a
  tap made by mistake can be taken straight back. **Cancelled is how
  he declines an order**; it needed no button of its own.
- **He never has to open a window to do the lot.** Both bulk buttons
  -- *Accept all* and *All delivered & paid* -- sit on each window
  card on the board itself. Twelve orders, one tap, without leaving
  the first screen. **Show him this one.**
- **A window whose hour has gone with orders still on it turns red**
  and says *Delayed*. Point at it and say nothing; he will tell you
  what it means.
- **What to load** — every product across every order in that window,
  summed. Ask him whether that is how he would want it grouped.
- **Products** -- the middle tab. Find a product, change its price,
  save: every customer sees the new price the next time they open the
  shop. **Add a product** takes its photo straight from his phone's
  camera. Let him change one price himself; it is the thing he will
  do most, and it used to be a file and a command.

## 4. Show him the customer's side of that — 2 minutes

Go back to the Shop link and open the order he just placed.

**Progress**: Order placed · Accepted and scheduled for delivery ·
Delivered and payment received — each with the time the shop actually
did it, and the ones that have not happened sitting grey with no time
beside them.

This is the answer to *"where is my order?"*, which is the only
question a customer ever phones a shop about. He will recognise the
phone call immediately.

**Then tap "Change this order".** The customer can change amounts
or take something out, on their own, up to an hour before the
window -- the same moment his orders close, because that is when he
starts packing. This is the answer to the OTHER phone call.

Ask him whether he wants that at all. A shopkeeper who would rather
be telephoned about a change is telling you something about his
customers, and it is one line to switch off.

## 5. What it costs — 1 minute

**Nothing.** No commission, no per-order fee, no monthly charge. The
hosting is free and the database is free at this size.

Blinkit and Zepto take **20–30% of every order**. That is the whole
argument, and it is worth saying once, slowly.

---

## Be honest about these, before he finds them

Say them yourself. Every one of them makes the rest more believable.

| | |
|---|---|
| **Prices are made up** | Realistic Mumbai MRPs, not his. He can correct them himself in the Store view's **Products** tab — or in bulk: there is a tool that prints a price list for him to mark up. |
| **The UPI id takes no money** | `demo.not.real@example` cannot resolve. The QR, the amount and the order code are all real; only the payee is not. His real id is a one-line change. |
| **The Marathi, Hindi and Gujarati have never been read by a speaker** | **Ask him to read them.** Switch to मराठी in front of him. This is the single most valuable thing he can give you in twenty minutes and it costs him nothing. |
| **The photographs are not his stock** | They are openly-licensed pack shots. 106 of 117 products have one; the rest are drawn. His own shelf, photographed on a phone against a sheet of white paper, would beat all of them, and he can now add them himself: **Products**, the product, **Take or choose a photo**. |
| **Customer sign-in is not proven** | The pill at the bottom right offers it, and the six-digit email has never been tested end to end. **Do not demo it.** It is only for a customer who wants their past orders on a second phone — nothing about the shop's side depends on it. |

---

## Ask him these — this is the real reason for the meeting

The app is a prop. The answers are the product.

1. **Are these the right products?** What does he sell most that is
   missing? What is on this list that he does not stock?
2. **Are three windows right?** 11–12, 3–4, 7–8. Should it be two?
   Four? Different hours?
3. **An hour before each window to pack — is that enough?**
4. **Who actually delivers**, and on what?
5. **Is 25 orders in a window realistic**, or is it 5, or 50?
6. **Would he want a minimum order?** There is none right now.
7. **Which products should "buy 2 get 1" sit on?** Six snack packs is
   a guess.
8. **When a customer says they paid and they have not** — what does he
   want the delivery person to do? Right now the app records the
   claim, keeps the money owed, and lets him tap **Mark unpaid** once
   he has looked -- but it cannot chase anybody.

Write the answers down in the room. Most of them are one number in
one file.

---

## After the demo

In rough order of what it buys you:

1. **His price corrections** — `perl tools/pricelist.pl > prices.txt`,
   hand him the file, read it back with `setprice.pl`. For a handful
   he can now just do it himself in the Products tab.

2. **Change the Store code. This one is not optional, and it is now
   more urgent than it was.**

   The code used to decide only whether a *button* was drawn — the
   database refused a stranger regardless, so leaking it got you a
   shop-shaped screen with nothing in it. That is no longer true. The
   code is now the actual credential: whoever types it reads every
   customer's name, phone and address.

   Two things make the current one unusable for real customers.
   Anybody standing in front of the shop would get it inside three
   guesses. And it was written into a commit message and pushed, so
   it is sitting in this repository's public history and does not
   need guessing at all.

   Costs nothing today, with invented orders. Costs a customer's
   address the moment there is a real one. So this runs **before** the
   shop takes its first order, not "soon":

   ```bash
   perl tools/setpin.pl <a long code>
   git add -A && git commit -m "new Store code" && git push
   ```

   Then run the SQL it prints, in Supabase → SQL Editor. **Both
   halves, or neither.** `shop.json` decides whether the gate opens
   and the database decides whether the board has anything in it;
   setting one without the other gives a Store view that opens onto
   an empty board.

   Make it **long** — ten characters, not six digits. bcrypt makes
   each guess slow, but a million guesses is hours, not years.

   Do not try to scrub the old one out of the history. It is pushed
   and public; forks and the API keep serving old objects, so a
   force-push buys a feeling rather than a fix. Rotating the code is
   what makes the leaked one worthless.

3. **His real UPI id** in `shop.json`, and `upi.demo` to false.

4. **Photographs of his own stock**, if he is willing. He can take
   them himself now, from the Products tab.
