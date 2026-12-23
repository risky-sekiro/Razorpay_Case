# AI build log: Offer Agent

By Rishiraj Ray. Track 1: Recover and Grow with AI.

**In short:** Claude did the research, building and testing. I chose the merchant, the problem and the product, and I dropped two working versions because they were not good enough.

## 1. AI tools and models

| Tool | Used for |
| --- | --- |
| Claude Opus 5.6 (Anthropic), in the Claude app | Research, options, sample data, code, drafts and testing |
| Claude's web search, code and browser tools | Reading public sources, building the prototype, filming it for the video |
| Whisper (speech to text) | Checking my recorded voice against the script |

No AI runs inside the prototype. Its agent is simulated, and the architecture is a design.

## 2. How I worked with it

I used one long working chat with a case-solving skill that set the order: research, options, my choice, then build. My course notes on agentic AI guided the architecture.

**My loop at each stage:** ask for options, test them against evidence, choose one, build it, then keep it or drop it.

**Prompts that changed the result** (shortened, not word for word)

| What I asked | What it led to |
| --- | --- |
| Find merchant types, what Razorpay already offers them, and what is still unsolved. | A problem that Razorpay does not already solve |
| Look at global players like Stripe. | A check that the gap is not only in India |
| Look Back is almost a dashboard. Go back. | My first change of direction |
| The merchant cannot tell how a live offer is doing against target, or how to get it back on track. Validate this. | The final problem, with evidence for and against it |
| An agentic system that acts daily. Check if it can work with Razorpay. | Offer Agent, and the limits on what software can change today |
| Create a high-level agentic architecture that can make this work. | Four agents, with fixed rules guarding the money |

## 3. One AI output I rejected, and why

**The output:** Look Back, a finished prototype, note and deck. It reported which past offers had brought extra sales.

**Why I rejected it:** it was almost a dashboard. It told the merchant what went wrong after the sale, when the money was already spent.

**What I did:** I went back to the problem and rewrote it around live offers.

| | Look Back (rejected) | Offer Agent (final) |
| --- | --- | --- |
| When it helps | After the sale | During the sale |
| What it gives | A report | A cause and a fix |
| Who does the work | The merchant | The agent, inside her limits |

There was one more step in between. I also dropped Offer Planner, a tested tool for planning before a sale, because its impact was not high enough. Its offer calendar and true cost now support Offer Agent.

## 4. What AI did and what I decided

| Area | What Claude did | What I decided or did |
| --- | --- | --- |
| Market | Sized large merchants and SMEs | Large merchants first. SMEs are small tickets in a crowded market. |
| Problem | Suggested recovering failed payments | Turned it down, and chose offers for retail chains |
| Product | Offered features and checked what is possible | An agent that finds the cause and acts daily |
| Priority score | Suggested effort 6 and confidence 50% | Changed them to 4 and 70%. This is my judgment, and a pilot would test it. |
| Prototype | Wrote all the code and sample data | Set the look, asked for a rebuild when it was clunky, and added the Simulate and Architecture walkthroughs |
| Product note | Drafted and trimmed it | Edited it, chose the metrics, and rejected evidence that rested on one company |
| Video | Filmed the prototype and added captions and music | Recorded the voice, and asked for more time on the problem |

## 5. Mistakes, checks and limits

**AI mistakes that were caught**

- It said Razorpay only counts how often an offer is used. A later search showed that Razorpay also advertises live offer analytics, so the gap was reworded.
- A draft called Paytm's 1.51 crore merchant subscriptions "storefronts". This was corrected against the source.
- Early forecasts gave almost every offer a 95% chance of success. They were reworked to show more doubt.
- A longer welcome message covered a button on phones. An older test caught it, and the message was shortened.

**How the work was checked**

- The prototype was tested on two laptop sizes and one phone size, including every step of both walkthroughs.
- Profit comes from a fixed formula, not from AI, so the same choices always give the same result.
- The note links to its public sources.

**Known limits and risks**

- I have not yet interviewed an offers lead. The problem rests on public evidence and my own judgment.
- The chain, brands, banks and all sales figures are made up. The ₹18.3 lakh result shows how the product works. It does not predict real profit.
- Some figures were read through news coverage or summaries, not the original reports.
- I found no public way for software to change live Razorpay offers. A real version needs Razorpay's support.
- A real agent could misread the cause when there is little data. The design makes it wait, ask before big changes, and check its own work the next day.

I used only public information and made-up data. I had no access to any merchant account.
