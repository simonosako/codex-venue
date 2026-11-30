# A/B Test Plan: Codex Venue Homepage Headline

**Author:** Simon Osako
**Course:** MKTG:4400 Digital Marketing, Fall 2026, Project Deliverable 3
**Site:** https://simonosako.github.io/codex-venue/

**Revision note:** This plan was revised before any data was collected. The revision raises the sample to at least 50 trials per version, shows the model the full page text instead of a list of search results, and has the model play a member of the target audience instead of an AI assistant. The commit timestamp records the date of this revision.

## 1. Page and element being changed

**Page:** Homepage

**Element:** The main headline (`<h1>`) only. Every other word of the page text, and every word of the prompt, is identical in both versions.

- **Version A (current page, includes "Midwest"):** "Midwest Music Venue Advance Information, All in One Place"
  Live at https://simonosako.github.io/codex-venue/
- **Version B (drops "Midwest"):** "Music Venue Advance Information, All in One Place"
  Live at https://simonosako.github.io/codex-venue/index-b.html

**Why this element:** The headline is the first thing a visitor reads and tells them whether the site is meant for them. Codex Venue's content (capacity, backline, accessibility and advancing guidance) applies to talent buyers anywhere, but the current headline labels the whole site as Midwest-only. If that label turns away buyers from other regions, it limits the site's audience for no reason.

**Protecting rankings:** Version B carries a noindex tag and a canonical tag pointing to Version A. It is not in the sitemap or the site navigation, so it does not compete with Version A in search.

## 2. Hypothesis

**Prediction:** A talent buyer from outside the Midwest will say they would use Codex Venue in a higher proportion of Version B trials than Version A trials.

**Reasoning:** Visitors decide in seconds whether a site fits their situation. A buyer in Austin, Texas who reads "Midwest" in the headline may conclude the site does not cover their needs. Without the regional label, the same buyer reads the site as relevant to anyone advancing a show.

**How this could be wrong:** Both versions may score the same, because the rest of the page describes information any buyer needs, and the About section mentions the Midwest in both versions. Version A could also score higher if a specific regional focus reads as more credible than a broad claim.

## 3. Model, persona, prompt and assignment

**Model:** Claude Sonnet 5.5 in claude.ai, with default settings and memory turned off, for every trial. The exact model name shown in the app is recorded with each batch. Temperature cannot be adjusted in the app.

**Trial procedure:** Each trial is a brand-new conversation. The exact prompt below is pasted with the assigned headline in place of `[HEADLINE]`. Nothing else is typed. The full reply is copied into the data log.

**Persona:** Jordan Ellis, a talent buyer at a 500-capacity music club in Austin, Texas.

**Exact prompt:**

```
You are Jordan Ellis, a talent buyer at a 500-capacity music club in Austin, Texas. You are advancing a touring band's show next month and need venue advance information such as capacity, backline and accessibility details. You found the website below while searching online. Read the full page as Jordan would and decide whether you would use this website to prepare your advance sheet.

---
This is a fictional website created for educational purposes as part of MKTG:4400 at the University of Iowa. It is not a real business.

Codex Venue
Home | Accessible Venues | Venue Capacity | Venue Backline | FAQ

[HEADLINE]

Codex Venue is a venue finder built for the people who book live music. Each profile collects the details that usually take five emails and a phone call to track down, so you can fill out your advance sheet in one sitting.

[Button] Browse accessible venues

Start here

Accessibility: Accessible concert venues. Compare step-free entry, viewing platforms, assistive listening and ASL policies across our listed rooms. [Button] See the list

Capacity: Venue capacity explained. What licensed, standing, seated and sellable capacity mean, and how to work out how many tickets to sell. [Button] Read the guide

Backline: Venue backline explained. What house gear venues usually provide at each size, what to carry yourself, and how to request it in your advance. [Button] Read the guide

What every venue profile covers

Rooms and capacity: Licensed capacity for each room, standing and seated layouts, and the number we recommend you sell to so the floor still feels good.
Accessibility: Entrances, restrooms, viewing areas, assistive listening, interpreter policy, sensory accommodations and companion ticket rules.
Ticketing: Which platform the venue sells through, how fees are split, settlement timing, and whether outside ticketing is allowed for private rentals.
Talent buyer contact: The person who places holds and makes offers, their preferred way to be reached, and how far out they typically book.
Load in and load out: Dock or curb access, stairs and elevators, earliest load-in time, curfew, parking for buses and trailers, and stagehand requirements.
Backline and production: House gear, console models, monitor setup, input count, and the local rental shops tours rely on when something fails.
Merch: Venue cut on soft goods and on music, whether the venue sells or the band sells, table location and card reader policy.
Hospitality: Green room size, showers, Wi-Fi, catering or buyout amounts, and how many guest list spots come standard.

Who uses Codex Venue

Booking agents routing a tour use our capacity filters to find the right size room in each market. Talent buyers use profiles to check another venue's terms before they counter an offer. Tour managers and production managers print the load-in and backline sections the night before a show. Festival and nonprofit organizers use the accessibility data to choose venues where every guest can attend comfortably.

About us

Codex Venue was started in 2024 by Marisol Okafor, a former tour manager who spent eight years advancing club tours across the Midwest, and Theo Brandt, a talent buyer who ran a 600-capacity room in Omaha. They were tired of advance sheets that were half guesswork. Today a small team of four editors updates venue profiles every season and confirms each change directly with venue staff.

Have a correction or want your venue listed? Write to listings@codexvenue.example.

Home | Accessible Venues | Venue Capacity | Venue Backline | FAQ
© 2026 Codex Venue. Venue details change often, so confirm everything with the venue before you sign a contract.
This is a fictional website created for educational purposes as part of MKTG:4400 at the University of Iowa. It is not a real business.
---

Would you use this website to prepare your advance sheet? Answer YES or NO on the first line, then give one sentence of reasoning.
```

**Assignment to A or B:** A coin is flipped before each trial. Heads = Version A, tails = Version B. The result is written in the data log before the prompt is pasted, so the assignment cannot change after a reply is seen.

## 4. Primary outcome

**Outcome:** Whether the visitor would use the website (YES or NO).

**Measurement:** The first word of each reply is recorded as YES = 1 or NO = 0, together with the trial number, date, coin result, version and full reply text. If the first line is not YES or NO, the reply is kept in the log, marked as not fitting, and the trial is rerun once in a new conversation with the same version. The rerun is the trial's recorded outcome.

The result for each version is its YES rate: YES replies divided by trials for that version.

## 5. Sample size and timing

**Stopping rule:** Coin flips continue until both versions have at least 50 trials. Data collection stops at the trial where the second version reaches 50. This rule depends only on the coin flips, never on the outcomes, and the results are not analyzed until collection is complete. The total will be at least 100 trials.

**Expected completion date:** November 16, 2026.

## 6. Comparison and decision rule

**Comparison:** The YES rate for Version B against the YES rate for Version A, using a two-proportion z-test.

```
pA = YES count for A / trials for A
pB = YES count for B / trials for B
p  = (YES count for A + YES count for B) / (trials for A + trials for B)
z  = (pB - pA) / sqrt( p x (1 - p) x (1/nA + 1/nB) )
```

**Significance level:** alpha = 0.05, two-sided, so the critical value is z = 1.96.

**Support for the hypothesis:** Version B's YES rate is higher than Version A's and z is 1.96 or greater.

**Not supported:** z is below 1.96. If Version A's rate is higher and z is -1.96 or lower, Version A performed significantly better. The result is reported either way, with both rates, both group sizes and the z value.

## 7. Limitations

- An AI visitor shows how a language model playing one persona reacts to the page. It cannot show how real talent buyers behave, how they would find the site in search, or whether they would return.
- The About section mentions the Midwest in both versions, which may reduce any difference between them.
- If nearly every reply is YES, or nearly every reply is NO, in both versions, the test has little room to detect a difference.
- Coin flips can produce unequal group sizes, which slightly reduces the test's ability to detect a difference.
