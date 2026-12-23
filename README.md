# Offer Agent

Razorpay case submission by Rishiraj Ray. Track 1: Recover and Grow with AI.

**[Open the prototype](https://risky-sekiro.github.io/Razorpay_Case/)**. It works in any modern browser, on a laptop or phone. No login needed.

Offer Agent helps the offers lead at a large electronics chain protect her sale profit. It finds why a live offer is failing and fixes it before the sale ends.

## What to try

1. **Simulate:** watch an 8-day sale play out, with each step explained. It takes under two minutes.
2. **Architecture:** see how a real version would work. Three sample offers move through the system: one it fixes alone, one it asks her about, and one it leaves alone.
3. **Use it yourself:** approve or refuse each suggestion, change the agent's limits, and move to the next day. The profit changes with your choices.

## How a real version would work

![Offer Agent architecture](docs/architecture.png)

- **AI judges.** Four agents find the cause, choose a fix and challenge it.
- **Fixed rules guard the money.** Sums, limits and safety checks run in plain code that the AI cannot change.
- **She stays in charge.** Small changes that can be undone go ahead. Big ones wait for her.

## What is real and what is not

- The sales, costs and profit are worked out live from made-up data.
- The AI is simulated. The architecture is a design and has not been built.
- The bank and product names are invented.
- It is not a Razorpay product and is not connected to Razorpay.
- I found no public way for software to change live Razorpay offers, so a real version would need Razorpay's support.

## Tools used

The prototype is one HTML file with no outside requests. I built it with Claude. The [AI build log](AI_BUILD_LOG.md) shows how, and what I decided myself. The look uses design values from Razorpay's open-source Blade design system.
