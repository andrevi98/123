# Credit sale page

A prepaid-credit sale page for ohiorealestatemedia.com, in the same look as the main
site. Agents buy credit up front, you add a bonus on top, and they spend it on shoots
over the next year.

It's one file, `index.html`, with no build step and no plugins. Everything you'd change
is in the `CONFIG` block near the bottom of the file, the same way the main site works.

What's on the page:

- **Hero** with a live countdown to the deadline, and a bar showing paid vs. bonus at the top level.
- **"Find my level" calculator.** The agent slides how many listings they expect and picks
  their usual video. The page picks the biggest level they'd actually use up and highlights it.
- **Level cards** with a Stripe "Buy" button each.
- **How it works**, **fine print**, and a **closing call to action**.
- **Sticky buy bar on phones.**
- **Automatic "sale ended" state.** At the deadline the countdown stops and every buy
  button turns into a call button.
- **Thank-you banner** when Stripe sends the buyer back to `?paid=1`.
- **Optional Google Analytics.** "Buy" clicks are logged as `begin_checkout` events.

## Setup (about 30 minutes)

### 1. Set your levels

In `CONFIG.levels`, each level is what the agent pays plus a bonus percentage:

```js
{ id: "producer", name: "Producer", pay: 5000, bonusPct: 20, stripeUrl: "" },
```

That level gives $6,000 of credit. The page works out the rest: the dollar bonus, the
real discount (bonus ÷ credit, 16.7% here), and how many videos it covers. Then set
`levelsAreExamples: false`.

### 2. Make a Stripe Payment Link for each level

In the Stripe Dashboard, go to **Payment Links → New**:

1. Add a product, e.g. **"Media credit: Producer ($6,000)"**, with a one-time price of **$5,000**.
2. Turn on collecting the customer's **name and phone number**. You need these to know whose credit it is.
3. Under **After payment**, choose to redirect to your website and enter
   `https://ohiorealestatemedia.com/creditsale/?paid=1`
   (this shows the thank-you banner).
4. Create the link, copy it, and paste it into that level's `stripeUrl`.

A level with no link shows **"Call to buy"** instead, so the page still works while you set this up.

Stripe card fees run about 3%, which is ~$300 on a $10,000 level. For the big levels,
consider turning on **ACH bank payments** in Stripe's payment method settings, which cost much less.

### 3. Set the deadline

```js
endsAt: "2026-12-31T23:59:59-05:00",   // -05:00 = Eastern (winter), -04:00 = Eastern (summer)
endsShort: "Dec 31",
endsLabel: "Dec 31 · 11:59 PM ET",
```

### 4. Check the fine print (important)

The terms in `CONFIG.terms` are a starting draft. Lines marked `draft: true` show a
yellow "Review" tag until you turn the tags off.

**Before you publish an expiry date, check it with your accountant or lawyer.** Prepaid
credit can count as a gift card or gift certificate under federal and Ohio rules, and
those limit how quickly prepaid value can expire. A common safe setup is that the
amount the agent paid never expires and only the bonus does.

### 5. Update the search text

If you change the numbers or the date, also edit the `<title>` and
`<meta name="description">` lines at the top of the file. Google reads those, not `CONFIG`.

### 6. Turn off the draft tags

```js
showDraftTags: false,
```

### 7. Put it on the site

Copy this folder into your site folder so the file sits at `creditsale/index.html`, then
deploy to Netlify the way you normally do (drag the site folder into **Deploys**, or push
to git). It goes live at **ohiorealestatemedia.com/creditsale/**.

Then link to it from the main site, for example with a banner or a button in the pricing section.

## Tracking each agent's balance

Stripe takes the payment, but it doesn't keep track of anyone's credit balance. You have two options:

- **Your booking portal.** If it supports prepaid credit or account balances, load each
  agent's credit there when they pay.
- **A simple sheet.** One row per purchase: agent, level, paid, credit, used, remaining,
  and expiry date. Update it after every shoot and email the agent their remaining balance.
  The page promises that email.

## Preview

Open `index.html` in a browser. To see the thank-you banner, add `?paid=1` to the address.
