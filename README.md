# AI Chat Widget That Books Appointments: What Actually Lands in Your Calendar, How a “Conversation” Gets Counted, and the Plans That Can’t Sell a Package or Gift Card

A chat widget can put a real appointment on your calendar without a phone call. It can also fail at the last step in ways the feature page never mentions: most of these tools won’t take a payment inside the chat, and several can’t sell a class, a bundle, a gift card or a subscription at all. The gap between $29 and $549 a month is mostly about how each vendor counts a “conversation,” and that definition decides whether a cheap plan covers you or runs out in ten days.

Below: CloseBot’s current plans and how its per-message billing works, a checklist for what “books appointments” should include, the counting rules at four competitors, and the limits that only appear in help docs.

> **Quick pick:** If you build bots for client accounts, CloseBot’s Agency plan is the one designed for it: **$0.012 per message** billed to you, re-billable at your own markup through client wallets, white-label client portal, 7-day trial. Testing it on a single business first? Start on **Free ($0)** with 100 AI messages a month, then $0.08 per message past the cap.
>
> 👉 [Compare CloseBot’s Free, Business and Agency plans](https://closebot.com/plans?fpr=li87)

## CloseBot’s plans, and the number that decides your bill

CloseBot sells three plan types, Free, Business and Agency, plus a custom Growth tier for agencies that need SLAs, compliance reviews, quarterly audits or very high volume. The pricing page quotes monthly rates. What it doesn’t do is quote a single flat price for every tier, because two of them are metered by message volume rather than by seats.

| Plan | What you get | Price | Billing | Get started |
| --- | --- | --- | --- | --- |
| **Free** | Build your own agent; 100 AI messages a month included; pay-as-you-go past the cap | **$0**, then **$0.08 per message** over 100 | Monthly | [Start on the Free plan](https://closebot.com/plans?fpr=li87) |
| **Business** | Flat monthly fee with messages included; no per-message charge until you exceed your limit; wallet-based overage protection | Monthly fee quoted on the plans page | Monthly | [See the Business plans](https://closebot.com/plans?fpr=li87) |
| **Agency** | Metered per message, re-billed to your clients at your own markup; client wallets funded by card through your Stripe account; white-label client portal; 7-day trial | **$0.012 per message** | Monthly | [Compare the Agency plan](https://closebot.com/plans?fpr=li87) |
| **Growth** | Custom tier for SLAs, compliance, quarterly audits and high volume | Custom quote | Custom | [Ask about the Growth tier](https://closebot.com/plans?fpr=li87) |

Two things about that table matter more than the numbers.

**The unit is a message, not a conversation.** CloseBot counts one message as one segment. Switch on the Agent Node with the “unlimited” option (many tools, large instruction sets) and you’re billed in token costs instead, which can mean more segments per message than you’d expect. If you run a long, branching sales flow, your effective cost per finished conversation is higher than the headline rate suggests.

**Storage is a separate line.** The knowledge library includes 1MB of text, which CloseBot equates to roughly 1,000 pages. Extra storage is sold as an add-on at $0.10 to $3.00 per MB per month depending on volume. Upload a big document set and this becomes a recurring cost that isn’t in the per-message rate.

## What “books appointments” has to include before you pay for it

Acuity’s help documentation for its Booking Assistant is the clearest published breakdown of what a booking conversation actually involves, and it works as a test for any vendor. A client is walked through:

1. **Service selection**, including a “Help me decide” path or a typed description of what they need.
2. **Add-ons** attached to the chosen appointment type.
3. **Calendar choice** when a service runs across several calendars, or “No preference” under pooled availability.
4. **Time selection**, with recurring or multi-slot booking where you offer it.
5. **Waitlist** when the preferred slot is gone.
6. **A summary**, then a redirect to checkout for name, contact details, intake forms and payment.

That last step is where the category splits. Acuity hands the client to your checkout page, so payment and intake forms are collected. DocPilot and Frontivo both state plainly that they don’t take payments in the product. NextReply and Skaala send a Stripe payment link or rely on your existing booking page. If your service requires a deposit to hold the slot, confirm which of these six steps your shortlist actually completes before you buy.

Acuity’s own list of exclusions is worth reading twice: the assistant **can’t schedule classes, or sell packages, gift certificates or subscriptions**. A yoga studio or a clinic selling treatment bundles will hit that wall after setup, not before.

## The counting problem: $29, $99 and $299 buy very different amounts of the same thing

Same category, four pricing logics, and they aren’t interchangeable.

**Frontivo** defines a conversation precisely: one visitor within 24 hours, with up to 10 AI replies. Starter is $299 a month for 300 website chat conversations; Growth is $549 for 600 chat, social and email conversations; Website Chat Only is $149 for 300 chats plus 30 website voice minutes. So $299 buys at most 3,000 AI replies a month, and a chatty visitor who sends 30 messages still counts as one conversation.

**NextReply** prices at $29, $59 and $99 a month with a 7-day trial, and its free plan covers 50 visitor chats a month with the booking page included. No per-chat reply cap is stated, so 50 chats could mean 50 messages or 500.

**Skaala** starts from $29 a month with a 7-day trial, positions itself on setup speed (one line of code, live in under five minutes) and sends Stripe payment links inside the chat.

**CloseBot** bills per message and, on Agency, hands the metering to you so you can mark it up.

Put a number on it. A business that handles 300 short inquiries a month (two AI replies each) is well inside Frontivo’s Starter allowance and would pay CloseBot’s Agency rate about $7 in message costs. A business whose visitors ask five follow-up questions each is at 1,500 messages, still one Frontivo conversation apiece but a very different CloseBot bill. Per-conversation pricing rewards long answers; per-message pricing punishes them. Decide which shape your traffic has before comparing headline prices.

👉 [Check the current per-message rate on CloseBot’s plans page](https://closebot.com/plans?fpr=li87)

## Limits that only show up after go-live

**Acuity Booking Assistant.** Available only on the Standard (Growing) or Premium (Powerhouse) plans. Clients can type in any language, but the assistant replies only in English or Spanish. Conversation transcripts are deleted after 21 days, and the assistant doesn’t request personal information. No classes, packages, gift certificates or subscriptions.

**DocPilot.** Invite-only: clinics can’t self-register, and the Artificians team creates the account. There’s no public pricing at all, plans and limits (bookings, patients, services, AI tokens) are set per clinic, and billing isn’t visible in the product. No payments. No forgot-password link on the login page. Bookings live in DocPilot’s own calendar, and links to other clinic systems are scoped per project. A pilot banner stays up until a data processing agreement is signed. On compliance the page is explicit: “We do not claim certification.”

**Frontivo.** One widget covers one site; each location or website with different answers becomes a separate business account. No white-label. No payments, and store lookups for Shopify, WooCommerce and Wix are read-only.

**CloseBot.** It runs the conversation inside your CRM’s chat channels rather than as a standalone script you paste into a site, and reviewers describe connecting it to a HighLevel account and having it answer new leads there. That means setup includes CRM configuration and flow building. A G2 reviewer’s summary: “It’s not something you can just switch on and expect perfect results.” Another flags reporting, specifically attributing bookings between the bot and the human team. Trustpilot reviews from 2025 include complaints about complexity and changing features. The counterweight, from the same G2 set: fast first replies, a flow builder granular enough for complex sequences, and an API for the pieces that are missing.

## Side by side

| Tool | Price | Counting unit | Calendar | Payments in chat | Languages | Human takeover |
| --- | --- | --- | --- | --- | --- | --- |
| **CloseBot** | Free $0 (100 msgs); Business flat fee; Agency $0.012/msg; Growth custom | Per message/segment | Books appointments in conversation via CRM | Not stated | Not stated | Team replies in CRM |
| **Frontivo** | $149 / $299 / $549 per month | 1 visitor per 24h, max 10 AI replies | Built-in, Google, Outlook | No | Visitor’s language | Yes, from inbox |
| **NextReply** | Free (50 chats); $29 / $59 / $99 per month | Per visitor chat | Google Calendar (book, move, cancel) | Via booking page | Visitor’s language | Yes, AI steps back |
| **Skaala** | From $29 per month | Not published | Calendar and CRM | Stripe links in chat | 70+ | Not stated |
| **DocPilot** | Not published (per clinic) | Per clinic limits | Own calendar | No | Not stated | Clinic dashboard |
| **Acuity Booking Assistant** | Standard or Premium plan only | Not applicable | Acuity scheduler | Checkout redirect | Replies in English or Spanish | No |

## Which one fits

**One location, one calendar, want it live this week.** NextReply’s free tier (50 chats) or Skaala’s $29 entry, both with a 7-day trial on paid plans, get you a working widget without a sales call. Neither charges for setup time you don’t have.

**An agency running client accounts.** CloseBot’s Agency plan is the only one here built around reselling: $0.012 per message billed to you, client wallets topped up by card into your Stripe account, white-label portal, 7-day trial. The margin math is yours to set. The trade-off is that you’re configuring a CRM-based system, not pasting a script tag.

**A clinic with compliance questions.** DocPilot is built for that audience and is honest about its position (no certification claim, DPA signed before pilot mode ends, no diagnosis or emergency triage). You’ll need to email for access and accept per-clinic pricing.

**Already paying for Acuity Standard or Premium.** Turn the Booking Assistant on and see if it covers your service list. If you sell packages, gift cards or classes, it won’t.

**High-volume chat with voice.** Frontivo’s $299 and $549 tiers are the expensive end of this list, but the 24-hour conversation definition makes volume predictable and voice is included in the metered minutes.

Three things to confirm before you enter a card: what happens at your message or conversation cap and whether overage is automatic or requires a wallet top-up; how long conversation transcripts are kept (21 days at Acuity, configurable in DocPilot’s settings, unstated at several others); and whether you can export contacts, bookings and transcripts if you leave.

If the agency model is what you need, the Free plan at 100 messages is enough to test the flow builder against your own sales script before you commit to per-message billing.

👉 [Start with CloseBot’s Free plan or compare the Agency tier](https://app.closebot.com/a?fpr=li87)
