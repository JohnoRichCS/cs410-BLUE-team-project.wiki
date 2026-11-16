
**Authors:** Anthony Oliphant Jr, Shaavon Farrow, Johnovon Richards, Colby Scroggins, Patrick Cunanan, Mohumed Shemson

# Welcome to FAÍCT

FAÍCT (the **F**act **AI** **C**hecking **T**ool) is an evidence based web application designed to help undergraduate students evaluate questionable information using relevant and authoritative evidence.

## The Problem

Students frequently encounter information through social media, online research, generative AI tools, news sources, and conversations with others. Determining whether this information is accurate, reliable, or applicable to their individual circumstances can require significant time and effort.

For example, students may encounter conflicting information about financial aid, university policies, or academic claims they intend to use in coursework.

Although existing search engines and AI tools provide access to information, students may still need to identify authoritative sources, determine which conditions apply to their situation, and evaluate whether the available evidence actually supports a claim.

FAÍCT assists with this process by organizing evidence, identifying missing context, and providing transparent verification results.

## What FAÍCT Does

A user submits a claim as text. FAÍCT then:

1. **Classifies** the claim by topic and type.

2. **Identifies conditions and missing context** that may affect the interpretation or verification of the claim.

3. **Retrieves evidence** from Google's Fact Check Tools API, using Brave Search as a fallback when usable fact check evidence is unavailable.

4. **Filters, ranks, and scores evidence** using trusted source rules, topic specific source priorities, and relevance scores.

5. **Analyzes** the claim against the retained evidence using an AI model and produces a credibility verdict.

6. **Displays and saves** the verification result, including the submitted claim, topic, verdict, confidence score, explanation, and associated evidence, so the user can review it later.

FAÍCT returns one of three credibility verdicts:

- **Supported:** The available evidence supports the submitted claim.
- **Contradicted:** The available evidence contradicts the submitted claim.
- **Unable to verify:** The available evidence is insufficient to establish a conclusion.

Each result includes a plain language explanation and links to the retained evidence when available.

## Example Student Use Case

An undergraduate student receiving financial aid is considering withdrawing from a course but has heard that dropping a class will automatically cause them to lose all of their financial aid.

The student can submit this claim to FAÍCT to:

- Evaluate the general claim against authoritative evidence.
- Identify relevant conditions and missing information.
- Review applicable university and federal sources.
- Understand which factors may affect their individual circumstances.
- Save the verification and supporting evidence for later review.

FAÍCT helps the student investigate the claim and prepare for an informed decision. It does not independently determine the student's final financial aid eligibility.

## What FAÍCT Does Not Do

FAÍCT does not publish or modify user content, moderate third party platforms, or take actions on a user's behalf.

FAÍCT does not guarantee that every verification result is correct. The system's AI analysis depends on the quality, relevance, and availability of the retrieved evidence.

FAÍCT is a content verification tool designed to help users make informed decisions and is not intended to be a replacement for human judgment, independent research, or official institutional guidance.

## Where to Go Next

See the **[Table of Contents](Table-of-Contents)** for the complete user manual, or visit one of the following pages:

- **[Submitting a Claim](Submitting-a-Claim):** Learn how to submit a claim for verification.
- **[Understanding Your Results](Understanding-Your-Results):** Learn how to interpret verdicts, confidence scores, and explanations.
- **[Reviewing Supporting Evidence](Reviewing-Supporting-Evidence):** Understand how evidence is retrieved, filtered, ranked, and scored.
- **[Viewing Your History](Viewing-Your-History):** Access previous verification results.
- **[Viewing a Saved Verification](Viewing-a-Saved-Verification):** Review a previously saved claim and its associated evidence.
- **[Troubleshooting](Troubleshooting):** Find information about common issues and error messages.
- **[Glossary & Definitions](Glossary-and-Definitions):** Review terminology used throughout FAÍCT.
- **[References](References):** Explore the sources and resources supporting our project.
