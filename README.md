# Clarity Session Analysis Skill

A Claude skill for analyzing Microsoft Clarity session recordings and writing up structured behavioral observations and insights into a Google Sheet.

Built for Headout's growth and product teams, but adaptable to any team running Clarity on a booking or e-commerce funnel.

---

## What It Does

You give Claude a research brief (which pages, which product IDs, how many recordings), and it will:

1. Pull funnel context from Mixpanel to understand where drop-offs are happening
2. Set up the right filters on Microsoft Clarity
3. Go through session recordings one by one using Chrome in agent mode
4. Write up a structured observation and insight for each session
5. Compile everything into a new Google Sheet with individual recordings, synthesized insights, and action items

---

## Prerequisites

You need the following tools connected in Claude before using this skill:

- **Chrome MCP** with agent mode enabled
- **Mixpanel MCP** (optional but recommended for funnel context)
- **Google Drive MCP** (for creating the output sheet)
- Access to your Microsoft Clarity project

---

## Installation

1. Copy the contents of `SKILL.md`
2. Open [Claude](https://claude.ai) and go to your Project
3. Paste it into the Project instructions

That's it. Claude will now follow the skill's workflow whenever you ask it to analyze Clarity recordings in that Project.

---

## How to Use It

Start a conversation in your Project and describe what you want analyzed. Claude will ask a few clarifying questions before starting. You can also front-load the brief to skip the back-and-forth.

### Minimal prompt

```
Go through Clarity recordings for the select page of TGID 12345.
```

### Full brief (gets you started faster)

```
Analyze Clarity recordings for the select and checkout pages of TGID 12345.
Platform: Desktop only.
Date range: Last 14 days.
Go through 25 recordings, sorted by duration.
Focus on drop-offs after variant selection.
```

Claude will confirm the brief, check Mixpanel for funnel context if available, set up the Clarity filters, watch the recordings, and write everything into a new Google Sheet.

---

## What Claude Will Ask You

If you do not include these in your prompt, Claude will ask:

| Question | Default if not specified |
|---|---|
| What pages or TGIDs to filter on? | Will ask, no default |
| How many recordings? | 40 |
| Platform scope? | Will ask, no default |
| Date range? | Will ask, no default |
| Any specific user segment? | None |

---

## Output Format

Claude creates a Google Sheet with three tabs:

**Tab 1: Individual Recordings**
One row per session. Columns: Link, Platform, TGID/TID or Country, Observation, Insights, AI Observation (Optional).

**Tab 2: Compiled Insights**
Cross-session synthesis. Columns: Insights, Compiled Insights, Action Items. The compiled column groups patterns across all sessions into numbered themes. Action items are specific to pages and UI elements.

**Tab 3: Funnel Context** (if Mixpanel data was available)
Funnel steps with conversion rates and a column linking each drop-off step to session observations that explain it.

---

## Behavioral Patterns Claude Flags

The skill has hard-coded interpretation rules so Claude does not misread common signals. Key ones:

- **Inactivity or cursor moving to top of screen**: Treated as a likely tab switch to a competitor, not "the user was reading carefully"
- **Looping between checkout and product details**: Flagged as a re-validation loop, where the user is struggling to justify the price against the inclusions
- **High-velocity navigation with no exploration**: Flagged as a returning visitor with pre-validated intent
- **Session ending at sign-in**: Flagged as a likely conversion, not a drop-off
- **User highlights or copies text**: Flagged as group-coordination behavior, likely sharing details with travel companions for approval
- **Multiple adds/removes at checkout**: Flagged as a calculator loop, where the user is using checkout to compute the total rather than confirm it

A full list of patterns and their interpretation rules is in `SKILL.md` under Step 4.

---

## Customizing for Your Product

The skill is built around Headout's funnel and URL structure. If you are using it for a different product, update the following sections in `SKILL.md`:

- **URL patterns** in Step 2 (replace Headout-specific paths with your own)
- **Headout-Specific Context** section at the bottom (replace TGID/TID terminology with your own entity names)
- **Behavioral patterns** in Step 4 if your funnel has different friction points

---

## Contributing

If you spot a behavioral pattern that should be added to the interpretation constraints, open a PR with the pattern added to Step 4 of `SKILL.md`. Follow the existing format: Signal, Interpretation, Named pattern.
