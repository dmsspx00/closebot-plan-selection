# Marketing agency AI lead qualification: which CloseBot plan you actually need, what it costs, and when the $397 agency tier is overkill

Most marketing agencies should start on CloseBot's free plan, build one flow that replies in seconds, asks five qualifying questions and drops booked calls straight into the calendar, then move up only when message volume or client re-billing forces it. The paid tiers are **$397/month for Agency** (unlimited agents, unlimited sources, white-label client portal, re-billing) and a Business subscription priced by the message ceiling you choose, with **100 messages/month free forever** on the entry plan.

That is more pricing transparency than you'll get from most vendors in this category, several of whom won't quote a number until you sit through a strategy call.

> **Quick pick:** testing this on your own agency's inbound → free plan. Running qualification for clients and re-billing it → **Agency at $397/month**, which is the only tier with the white-label portal and the re-billing wallet. 👉 [See how the three plans split](https://closebot.com/plans?fpr=li87)

## The three CloseBot plans, side by side

| Plan | What you get | Price and billing | Who it's for | Link |
| --- | --- | --- | --- | --- |
| **Free** | 100 messages/month included, $0.08 per message above that | $0, monthly, free for as long as you stay under 100 | One flow, one business, low volume. The right place to prove the script before you sell it | [Start on the free plan](https://app.closebot.com/a?fpr=li87) |
| **Business** | 500 messages/month included in the subscription; you pay more monthly to raise the ceiling, and higher ceilings get bulk pricing; overage billed at 2× the per-message rate from a prepaid wallet | Monthly, set by the ceiling you pick | Agencies running their own inbound at steady volume, not reselling | [Check current Business pricing](https://closebot.com/plans?fpr=li87) |
| **Agency** | **$397/month** for unlimited agents and unlimited sources, white-label client portal, re-bill all costs, unlimited team seats, unlimited training uploads, up to 100k AI replies, 7-day trial | $397/month plus **$0.012 per message**, which you re-bill to clients at whatever markup you set | Agencies selling done-for-you AI qualification as a service | [Compare the Agency tier](https://closebot.com/plans?fpr=li87) |

Two things about that table that decide real money.

Message accounting isn't always one message, one charge. CloseBot bills one message as one segment, except when you use the Agent Node with tools and long instructions unlocked, in which case billing switches to token segments and a single reply can cost more than one segment. If you plan a heavy Agent Node build, model that before you promise a client a flat rate.

The Agency per-message rate has moved. The plans page currently quotes $0.012 per message on agency accounts. An earlier help-centre article quoted $0.006. Ask which applies to your account before you set client pricing, because your margin on a re-billed service sits entirely in that spread.

## Where agency lead qualification actually breaks

The enquiry arrives through a form, a LinkedIn message, an email referral or a calendar booking. Someone has to read it, check whether the company is already in the CRM, look up the prospect, judge it against your service list and minimum engagement, reply, update the record, assign an owner, set a follow-up, and then reconstruct the whole context before the discovery call. That's eight steps, and five of them are pure admin.

The failure pattern is consistent across agencies: obvious high-value enquiries get answered fast, weaker ones sit for a day or three because nobody knows who owns them, referral leads get a different (usually sloppier) process than web leads, and senior people end up on discovery calls where budget, timing and decision authority were never confirmed.

The numbers attached to that pattern are not small. A managing partner spending 20 minutes a week reviewing ten weak enquiries loses more than 170 hours a year. Across marketing and creative agencies, the broader operational leakage sits somewhere in the **$60,000 to $180,000 annual range**; lead qualification isn't always the biggest slice of it, but it's the most visible, because it eats senior capacity, conversion and the quality of work you agree to take on.

On the sales-development side, a rep spends **3 to 5 hours a day** reading replies, checking LinkedIn and cross-checking CRM records. At a $50,000 salary that's **$75 to $125 a day** just to triage an inbox. An AI qualification layer handles the same hundred leads in minutes, and the response gap is the part clients feel: under 30 seconds versus the better part of a day.

## What a qualification flow that actually works looks like

A score that doesn't route anywhere is a number, not a process. The rule set below is the part most agencies skip, and it's the part that decides whether the bot protects your senior team or embarrasses you in front of a prospect.

**Score on three axes, 100 points total.**

- **Fit, 40 points:** company size, industry, the services you actively want to sell, geography.
- **Behavior, 40 points:** opened three or more emails, clicked the pricing page, replied to outreach.
- **Timing, 20 points:** hiring activity in the last 90 days, a funding announcement, a stated launch date.

**Then subtract.** Industry outside your ICP, −20. Previous "not interested" or unsubscribe language in the history, −30.

**Backtest before you go live.** Run the model against 100 closed deals, 50 won and 50 lost. If your lost deals are scoring above 70, your weights are wrong. Adjust and rerun before a single live lead touches it.

**Use behavior triggers for routing, not just scoring.** A lead that visits the pricing page twice in seven days converts at roughly 40%, against 8% for a single visit. That gap is a routing rule: two visits in a week means a human gets notified today, not a nurture email in a month.

The four dimensions that matter for agency work are budget, timeline, decision authority and fit. Fit is the one that needs a human escape hatch. Rules set too tight reject the small, well-run project that turns into a $120,000 retainer, and a two-line enquiry saying "we need social content support" can be either a $2,000 monthly task or the front end of something much bigger. Build a review queue for rejected and escalated leads, and read it weekly for the first month.

Then wire the output into the workflow. The score has to create a task, assign an owner, and trigger the follow-up sequence when the prospect goes quiet. Otherwise you've automated the judgement and left the leaking part manual.

Track four numbers after launch: time from enquiry to first response, qualified opportunities reaching discovery, no-response follow-up completion rate, and proposal conversion by source and client profile.

## What this actually costs over two years

The subscription is the small number. Here is the arithmetic on the published rates.

| Scenario | Messages/month | Monthly cost | Year one |
| --- | --- | --- | --- |
| Free plan, under the cap | 100 | $0 | $0 |
| Free plan, 300 messages | 300 | $16 in overage | $192 |
| Agency plan, small book | 5,000 | $397 + $60 | $5,484 |
| Agency plan, busier book | 20,000 | $397 + $240 | $7,644 |

Year two looks the same unless your volume grows or you raise a Business ceiling. The plans page quotes monthly figures, so budget the monthly rate times twelve rather than assuming an annual discount exists.

Three costs sit outside that table. First, build and maintenance time: the flow builder gives fine control, and reviewers consistently describe onboarding as effortful even when the documentation is good. Budget a real block of hours for the first flow and a couple of hours a month for script changes. Second, if you use the Agent Node, token-based billing can push cost per conversation above the segment rate. Third, the model API question is genuinely unresolved in CloseBot's own materials: the V2 documentation says you supply your own Anthropic or OpenAI key and pay the provider separately, while the plans page states that bring-your-own-key isn't allowed for security reasons. Those two statements can't both be current. Get it in writing before you build a pricing model on top of it.

Against the $60,000 to $180,000 leakage range, $5,000 to $8,000 a year is not the interesting number. The interesting number is whether the flow stops senior people from taking calls that should never have been booked.

## Who shouldn't buy this

**Agencies with fewer than roughly 30 inbound enquiries a month.** At that volume, a shared inbox and a 15-minute daily triage ritual costs nothing and keeps you close to the market. The free plan is fine for testing, but don't buy a tier to solve a volume problem you don't have.

**Agencies whose sales process is still changing weekly.** If your qualifying questions get rewritten every time you lose a deal, you'll rebuild the flow every time too. Run it manually for two weeks first, write down the five questions that actually predict a good client, then automate those.

**Anyone who needs the phone answered.** CloseBot is conversation AI for chat-style channels, with native integration into HubSpot and HighLevel. If your enquiries arrive as calls and you want an agent picking up and qualifying by voice, that's a different product category, and you should be looking at voice-first tools rather than a chat flow with a phone number bolted on.

**Agencies not on HubSpot or GoHighLevel.** Those are the two native integrations. Everything else means more implementation work, and reviewers already flag legacy-system connections as the fiddly part.

## How the alternatives compare

| Route | What it is | Published pricing | What to know |
| --- | --- | --- | --- |
| **Falka** | AI setter built for agencies: white-label, one workspace per client, unlimited clients, client-facing reports with cost per qualified meeting | None published; 14-day free trial, no card, free setup, tiered partner pricing on request | Billing can be flat monthly, per qualified lead, or per booked meeting; the vendor recommends flat fee for predictability |
| **Bird Marketing** | Done-for-you AI sales and qualification service, not self-serve software | None published; quote by form, 24-hour response claimed | Deployment quoted at 1–3 weeks; you're buying an implementation, not a login |
| **Thinxster** | Agency service with multi-channel qualification and separate flows for cold inbound versus warm referrals | None published; 30-minute strategy call, then a fixed-scope proposal | Unqualified leads go to long-term nurture rather than being discarded |

Every performance figure these three publish (qualification rates, close-rate multiples, meeting volume) is vendor-reported, on different definitions, and can't be compared with each other or added up. Take them as marketing until you've seen a client's own dashboard.

CloseBot's practical advantage in that lineup is that you can price the decision before a sales call. Free tier, a $397 agency tier, a published per-message rate, and a 7-day agency trial. If you're two steps away from pitching AI qualification as a service line, that saves you a week of discovery calls. 👉 [See the plan comparison and start the agency trial](https://closebot.com/plans?fpr=li87)

## Questions agencies ask before signing up

**Will the bot reject leads that are actually good?** It will if your rules are too tight. Keep the human review queue for rejections and escalations, and read it weekly for the first month. The cost of a false negative is much higher than the cost of a false positive, because a false positive wastes a 30-minute call and a false negative loses the account.

**What happens to leads that don't qualify?** That's a design decision, not a product feature. The sensible pattern is a long-term nurture sequence with re-engagement when the prospect's situation changes, plus a separate, looser threshold for referrals. Build both before launch.

**Do clients see CloseBot's branding?** Not on the Agency plan, which includes a white-label client portal. That's the main functional reason to pay $397 rather than running everything on Business: the portal and the re-billing wallet are agency-only.

**How long until it's live?** No deployment timeline is published, and reviewers describe onboarding as taking real effort even with solid documentation. The 7-day agency trial is enough to build one flow end to end and see how much of your own time it takes.

**Do I need my own OpenAI or Anthropic key?** CloseBot's documentation and its plans page currently say different things. Confirm on the plan you're buying, because it changes your cost per conversation.

**Is the reporting good enough to show a client?** Mixed. Reviews praise the flow builder's control and the GoHighLevel custom-value integration, and flag attributing bookings between bot and human team as the weak spot. If you're re-billing, decide up front how you'll split credit for a booked call. One directory shows 4.7 across 10 verified reviews, with complaints clustering around onboarding effort, occasional errors and price.

## Which plan to pick

Only running text-channel qualification on your own inbound → free plan, and stay there while you're under 100 messages a month. At 300 messages you're paying $16 in overage; compare that against the Business ceiling price before upgrading.

Selling qualification to clients, or needing a portal with your logo on it → Agency at $397/month. At 5,000 messages a month you're at $457 all-in, and the re-billing markup is where the service line makes money.

Needing a voice agent that answers the phone → not this, not yet.

Before you pay, confirm two things: whether the 7-day agency trial is long enough to run a full enquiry cycle through your own pipeline, and exactly how overage is charged on the tier you choose. Both answers change the number you should be comparing against your current cost of doing this by hand. 👉 [Pick your plan on CloseBot's pricing page](https://closebot.com/plans?fpr=li87)
