---
name: clarity-session-analysis
description: >
  Analyzes Microsoft Clarity user session recordings for Headout and synthesizes
  behavioral observations and insights into a new Google Sheet. Use this skill
  whenever the user wants to analyze Clarity sessions, review user behavior on
  Headout funnel pages, understand drop-off patterns, build a Clarity analysis
  doc, or investigate UX issues on the Select, Checkout, Experience, or
  post-purchase pages. Trigger this skill for any request involving session
  recordings, user behavior analysis, Clarity recordings, funnel drop-off
  investigation, or creating an observations/insights spreadsheet. Always use
  this skill even if the user says "just go through a few recordings." The full
  workflow is necessary to produce quality outputs.
---

# Clarity Session Analysis Skill

This skill guides Claude through analyzing Microsoft Clarity session recordings
for Headout and writing up structured observations and insights into a new Google
Sheet, matching the format and analytical depth of the existing reference sheets.

---

## Required Tools
- **Chrome MCP** (Agent Mode): to navigate and watch Clarity recordings
- **Mixpanel MCP**: to understand the funnel context before starting
- **Google Drive MCP**: to create the output Google Sheet

---

## Step 0: Clarify the Brief

Before doing anything, confirm these inputs with the user. Do NOT proceed until
you have them all:

1. **What is being analyzed?** (funnel step, feature, experiment, page)
2. **TGIDs / TIDs / URL constraints**: what pages or product IDs to filter on?
   Ask the user to share these, or if Mixpanel data is available, derive from there.
3. **Platform scope**: Desktop, Mobile Web, iOS, Android, or all?
4. **Number of recordings**: default is **40** unless specified. Always ask:
   > "How many recordings would you like me to go through? Default is 40."
5. **Date range**: last 7 days, 14 days, or a specific range?
6. **Any specific user segment**: e.g. drop-offs only, sessions with rage clicks,
   specific countries, etc.

---

## Step 1: Understand the Funnel via Mixpanel (if applicable)

If a Mixpanel funnel is relevant or the user has provided one:

1. Use the Mixpanel MCP to pull funnel data for the relevant TGIDs/TIDs.
2. Identify the biggest drop-off steps (e.g. Select to Checkout, Checkout to Payment).
3. Note conversion rates per step. This will contextualize what you observe in sessions.
4. Note any A/B test variants that are live (group pricing vs per-person, etc.).
5. Keep funnel data in context throughout the session review. Every observation
   should be evaluated against "does this explain the funnel drop-off?"

If no Mixpanel context is provided, skip this step but note it in the sheet.

---

## Step 2: Set Up Clarity Filters

Go to [Microsoft Clarity](https://clarity.microsoft.com) using Chrome MCP in
agent mode.

Set the following filters in the Recordings tab:

- **URL filter**: Use the URL patterns provided by the user. Common Headout patterns:
  - Experience page: `headout.com/*/[TGID]` or `headout.com/tour/[TGID]`
  - Select page: `headout.com/book/[TID]` or containing `/select`
  - Checkout: containing `/checkout`
  - Post-purchase: containing `/confirmation` or `/manage-booking`
  - MB (Merchant Branded) pages: custom domain patterns
- **Platform**: filter to the agreed scope
- **Date range**: apply as agreed
- **Additional filters**: apply any segment filters (rage clicks, dead clicks,
  specific countries, etc.)

If URL structure is ambiguous, ask the user:
> "Can you share the exact URL pattern or a sample URL from the page you want
> analyzed? I'll use this to set the Clarity filter."

Sort recordings by **duration descending** by default (longer sessions give richer
behavioral data), unless the user wants drop-offs specifically, in which case
sort by **drop-off rate**.

---

## Step 3: Watch and Document Recordings

Go through recordings one by one in agent mode. For each recording:

### What to note (Observation column):
Write a factual, blow-by-blow account of what the user did. Write in **present
tense narrative**. Be specific about UI elements interacted with. Include:
- Which pages/sections were visited, in order
- Specific CTAs clicked, accordions opened, fields filled
- Pauses or inactivity periods (flag them using the interpretation rules below)
- Scrolling patterns (how far they scrolled, did they scroll back up)
- Rage clicks, dead clicks, repeated interactions
- Where the session ended

### What to note (Insights column):
Analytical interpretation of the observation. Write in **third-person analytical
tone**. Use named behavioral patterns (see below). Connect behavior to business
hypotheses. Be specific. Don't say "user dropped off"; say why the pattern
suggests they dropped off and what the implication is.

### Metadata to capture per recording:
- **Link**: Clarity recording URL (direct link to the session)
- **Platform**: iOS / Android / Desktop / M-web
- **TGID/TID or Country**: as relevant to the analysis context
- **Observation**: (see above)
- **Insights**: (see above)
- **AI Observation** (Optional): Flag any technical bugs, copy errors, layout
  breaks, or UX issues that are independently observable regardless of user intent.

---

## Step 4: Apply Behavioral Interpretation Constraints

These are hard-coded interpretation rules. Apply them consistently to every session:

### Tab Switch / Competitor Comparison
- **Signal**: Mouse pointer moves to the top of the screen (toward browser tabs),
  OR user goes inactive for 30+ seconds mid-funnel.
- **DO NOT write**: "The user was reading the page carefully" or "the user was
  thinking about their decision."
- **DO write**: "The user went inactive for ~X seconds. Given the cursor movement
  toward the top of the screen, this strongly suggests the user switched browser
  tabs, likely to a competitor site for price or inclusions comparison."
- **Named pattern**: `cross-platform price validation` or `competitor comparison window`

### Inactivity After Seeing Group/Total Price
- **Signal**: User selects group size at checkout, then goes inactive or scrolls
  slowly without acting.
- **Interpretation**: The multiplied total triggered sticker shock. They are
  computing whether the value justifies the cost and may be validating externally.
- **Named pattern**: `price-reveal sticker shock` or `checkout stall`

### Looping Between Checkout and Product Details
- **Signal**: User hits checkout, then goes back to select/experience page to
  re-read inclusions, then returns to checkout and repeats.
- **Interpretation**: The user is trying to rationalize the final price against
  the perceived value of inclusions. The value-to-price ratio is unclear at the
  final step.
- **Named pattern**: `re-validation loop`

### Returning Visitor / High-Velocity Navigation
- **Signal**: User skips all exploratory phases, jumps directly to select/checkout,
  fills fields quickly.
- **Interpretation**: Likely a returning visitor with pre-validated purchase intent.
  They did their research in a prior session.
- **Named pattern**: `returning visitor profile` or `pre-validated intent`

### Recording Cuts Off at Sign-In
- **Signal**: Session ends at sign-in prompt or authentication step.
- **Interpretation**: Likely converted. Authenticated users create a new session.
  Flag as probable conversion.
- **Named pattern**: `likely converted post-auth`

### Support Interaction Followed by Drop-Off
- **Signal**: User opens chat/support, then closes it and goes inactive or drops off.
- **Interpretation**: There was an information gap large enough to escalate. The
  support interaction either failed to resolve or surfaced a deal-breaker.
  The drop-off was likely triggered by the call/chat content, not the UI.
- **Named pattern**: `offline support escalation`

### Copying Text / Trying to Copy Price
- **Signal**: User highlights text, tries to right-click, or selects text on the
  select/experience page.
- **Interpretation**: User is copying details (likely price, inclusions, or
  experience name) to paste into a search or share with group members for
  comparison/approval.
- **Named pattern**: `group-coordination behavior` or `external comparison export`

### Rage Clicks / Dead Taps
- **Signal**: Multiple rapid clicks on a non-interactive or slow element.
- **Interpretation**: User expected interactivity that doesn't exist, or there is
  a performance issue causing frustration.
- **Named pattern**: `interaction expectation mismatch` or `rage click friction`

### Cursor to Top-Right (Mac) or Address Bar
- **Signal**: Mouse moves toward top-right corner on Mac (close/minimize area)
  or address bar.
- **Interpretation**: User likely typed a competitor URL directly or opened a new
  tab. This is a stronger signal than generic inactivity. They had a specific
  destination in mind.
- **Named pattern**: `direct competitor navigation`

### User Returns After Long Inactivity and Converts
- **Signal**: 5+ minute gap in session, user returns and completes checkout.
- **Interpretation**: This is a "comparison win." Headout's offering survived
  competitive comparison and the user returned to convert.
- **Named pattern**: `comparison win` or `deferred conversion`

### User Bounces Between Multiple Variant Cards at Checkout
- **Signal**: User adds/removes tickets or toggles between variants at the checkout
  page specifically.
- **Interpretation**: Cart comprehension breakdown. User is using the checkout
  as a calculator to understand pricing, not as a final confirmation step.
- **Named pattern**: `calculator loop`

---

## Step 5: At End of Each ~10 Sessions, Spot Cross-Session Patterns

After every ~10 sessions, do a quick mental check:
- Are users consistently dropping off at the same funnel step?
- Is there a recurring behavioral signal (e.g., every session has a tab switch
  after price reveal)?
- Are there platform-specific differences emerging?

Note these emerging patterns. They will feed the Compiled Insights section.

---

## Step 6: Write the Google Sheet

Once all recordings are done, create a new Google Sheet via the Google Drive MCP.

### Sheet structure:

**Sheet 1: Individual Recordings**
| Link | Platform | TGID / TID / Country | Observation | Insights | AI Observation (Optional) |

Each row = one recording. Write exactly as documented.

**Sheet 2: Compiled Insights**
Three-column table:
| Insights | Compiled Insights | Action Items |

- **Column A**: Copy each individual insight from Sheet 1
- **Column B** (merged across rows): Synthesize numbered key themes:
  1. What is the primary drop-off driver?
  2. What behavioral patterns were most common? (cite how many sessions)
  3. Are there platform-specific patterns?
  4. What information gaps did users hit?
  5. Were there any technical/copy issues observed?
- **Column C** (merged across rows): Numbered action items. Be specific. Name
  the page, the element, and the desired outcome. Reference funnel metrics where
  possible.

**Sheet 3: Funnel Context** (if Mixpanel data was available)
| Step | Conversion Rate | Notes |
Pull from Mixpanel analysis. Add column: "Session Observations That Explain This Drop-Off"

---

## Writing Style Rules

Match the tone of the existing reference sheets exactly:

**Observation column tone**: Factual, narrative, present tense.
> "The user reads through the inclusions of the variant card, selects the date,
> and proceeds to the checkout page. They update the number of guests and go
> inactive for ~45 seconds before dropping off."

**Insights column tone**: Analytical, business-framed, confident but hedged where
appropriate. Use named patterns. Draw explicit cause-effect chains.
> "The user demonstrated high purchase intent by progressing to the final checkout
> step, but the session stalled immediately after the group total was revealed.
> The 45-second inactivity window combined with no further interaction strongly
> aligns with the `price-reveal sticker shock` pattern. The multiplied total
> failed to clear the user's mental price benchmark, likely informed by a prior
> competitor comparison."

**Things NOT to write**:
- "The user was confused" (too vague; specify what confused them)
- "The user liked the page" (unverifiable)
- "The user was thinking" (state the behavioral signal, then the interpretation)
- "The user dropped off" with no explanation of why

**Calibrating confidence**:
- Use "strongly suggests" for multi-signal patterns
- Use "indicates" for a single clear signal
- Use "likely" for inferred competitor behavior
- Use "making an assumption that" when explicitly speculating beyond the recording

---

## Common Headout-Specific Context

Keep this in mind when interpreting sessions:

- **TGID**: Tour Group ID (maps to an experience/product page)
- **TID**: Tour ID (maps to a specific variant/card within a TGID)
- **MB**: Merchant Branded page (partner-hosted, often first-time Headout visitors)
- **Select page**: the variant selection step after the experience page
- **Group pricing variant**: a variant priced per group, not per person. Users
  often misread it as per-person or get sticker shock at checkout when the group
  total is revealed.
- **Per-person variant**: standard pricing that multiplies by headcount at checkout
- **Funnel**: Experience page > Select page > Checkout > Payment > Confirmation

---

## Output Checklist Before Submitting Sheet

- [ ] All recording links are included (Clarity permalink, not session ID)
- [ ] Platform tagged for every row
- [ ] TGID/TID or Country tagged as relevant
- [ ] No observation row says "user dropped off" without an insight explaining why
- [ ] All inactivity periods are interpreted using behavioral signals (not as "reading")
- [ ] Compiled insights are numbered and reference specific session counts
- [ ] Action items reference specific pages and elements
- [ ] Sheet shared with the user via Google Drive link
