
**Authors:** Anthony Oliphant Jr, Shaavon Farrow, Johnovon Richards, Colby Scroggins, Patrick Cunanan, Mohumed Shemson

# Understanding Your Results

Upon submitting a claim (see [Submitting a Claim](Submitting-a-Claim)), the results page displays the following, presented from top to bottom.

<img width="1033" height="894" alt="image" src="https://github.com/user-attachments/assets/4b5aeb1c-4e5f-4be3-a7b5-6314c24f8700" />


## Claim Analyzed

The exact text you submitted, displayed back to you for reference and confirmation.

## Claim Classification

- **Category** - The topic assigned to the claim by FAÍCT (for example, Health, Finance, or Education). This category also determines which sources are prioritized when ranking evidence.
- **Claim Type** - Factual, Statistical, Causal, Comparative, Predictive, Conditional, Opinion, or Other.
- **Conditional Claim** badge - Shown only if the claim is dependent upon a condition or qualifier.
- **Detected Conditions** - Lists each identified condition if the claim is deemed conditional.
- **Additional Context to Verify** - Additional information needed to contextualize the results, if applicable.

## Credibility Verdict

The system assigns one of three verdicts to each analyzed claim:

| Verdict | Meaning |
|---|---|
| **Supported** | The retained evidence supports the claim. |
| **Contradicted** | The retained evidence contradicts the claim, or shows it is misleading. |
| **Unable to verify** | The available evidence is insufficient to establish a definitive conclusion. |

## Confidence Score

Next to the verdict badge, a **confidence score** (0–100%) reflects FAÍCT's estimated confidence in its verdict based on the available evidence.

This score does not represent a statistically validated probability that the verdict is correct or that the claim itself is true.

Confidence and evidence relevance are different measurements. A source may be highly relevant to a claim while contradicting it or providing insufficient information to establish a conclusion.


## Verdict Explanation

A plain language explanation of the verdict. For a Supported or Contradicted result, the explanation describes the conclusion based on the retained evidence and identifies relevant supporting sources.

For an Unable to verify result, FAÍCT explains why the available evidence is insufficient to establish a conclusion.

If no relevant evidence is found, the system displays:

> Not enough relevant evidence was found.

If all configured evidence retrieval services fail, the system displays:

> Evidence sources are temporarily unavailable.

An Unable to verify result does not establish that a claim is false. It indicates that FAÍCT could not establish a conclusion based on the available evidence.

## Supporting Evidence & Trusted Sources

Every evidence item FAÍCT retained for this claim, up to five, is displayed with its title, publisher, and a short excerpt.

Sources from the topic's priority list (for example, studentaid.gov and odu.edu for financial aid claims) are shown first when retrieved and retained. Evidence is ordered by relevance within each source priority group.

For additional information about how FAÍCT retrieves, filters, ranks, and scores evidence, see [Reviewing Supporting Evidence](Reviewing-Supporting-Evidence).

## User Feedback

Feedback buttons for flagging whether the result looked right. Feedback is not yet connected to a backend. See [Troubleshooting](Troubleshooting) for additional information.

Every completed verification result is automatically saved. See [Viewing Your History](Viewing-Your-History) to find it again later.
