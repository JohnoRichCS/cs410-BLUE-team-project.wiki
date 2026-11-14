**Authors:** Anthony Oliphant Jr, Shaavon Farrow, Johnovon Richards, Colby Scroggins, Patrick Cunanan, Mohumed Shemson

# Welcome to FAÍCT

FAÍCT (the **F**act **AI** **C**hecking **T**ool) is a web application that helps a user quickly check whether a claim they've encountered online actually holds up.

## The problem

Misinformation spreads rapidly across social media, news sites, and online communities, and the rise of AI-generated content has made that worse. Most users don't have the time to manually search for sources and cross-reference a claim themselves, so they either trust things they shouldn't or give up on checking at all. Existing fact-checking tools tend to be limited to a single platform, focused only on viral content, or restricted to plain text.

## What FAÍCT does

A user submits a claim as text. FAÍCT then:

1. **Classifies** the claim by topic and type, and flags whether it depends on a condition or qualifier.
2. **Retrieves evidence** from Google's Fact Check Tools API, falling back to a filtered web search when no fact-check review exists.
3. **Ranks and scores** that evidence — prioritizing topic-appropriate trusted sources and filtering out anything too weakly related to the claim.
4. **Analyzes** the claim against the retained evidence with an AI model and produces a verdict.
5. **Displays and saves** the result — claim, topic, verdict, confidence, explanation, and cited evidence — so it can be reopened later.

The user gets back one of three verdicts: **Supported**, **Contradicted**, or **Unable to verify** — always paired with a plain-language explanation and links to the actual sources behind it.

## What FAÍCT does not do

FAÍCT does not generate, publish, or edit content; it does not moderate or alter third-party platforms; and it does not act on a user's behalf beyond returning a credibility assessment. It is a decision-support tool, not a replacement for human judgment.

## Where to go next

See the **[Table of Contents](Table-of-Contents)** for the full page list, or jump straight to:

- **[Submitting a Claim](Submitting-a-Claim)** — how to check a claim
- **[Understanding Your Results](Understanding-Your-Results)** — how to read what FAÍCT gives back
- **[Viewing Your History](Viewing-Your-History)** and **[Viewing a Saved Verification](Viewing-a-Saved-Verification)** — reopening past results
- **[Troubleshooting](Troubleshooting)** — what to do when something looks off
- **[Glossary & Definitions](Glossary-and-Definitions)**
- **[References](References)**
