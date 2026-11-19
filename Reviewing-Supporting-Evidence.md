
**Authors:** Anthony Oliphant Jr, Shaavon Farrow, Johnovon Richards, Colby Scroggins, Patrick Cunanan, Mohumed Shemson

# Reviewing Supporting Evidence

FAÍCT retrieves and evaluates external evidence to help users determine whether a submitted claim is supported, contradicted, or unable to be verified.

The supporting evidence section allows users to review the sources associated with a verification and understand how the assessment was generated.

## Locating Supporting Evidence

1. Open the FAÍCT Dashboard.
2. Enter a claim for verification.
3. Select **Analyze Claim**.
4. Review the verification result.
5. Locate the **Supporting Evidence & Trusted Sources** section.
6. Select a source link to review the original information.

<img width="803" height="487" alt="image" src="https://github.com/user-attachments/assets/bcbbcdbc-defe-4a7a-a517-8e0c0ec5c178" />


See [Submitting a Claim](Submitting-a-Claim) for additional instructions.

## How Evidence Is Retrieved

FAÍCT uses external evidence providers to locate information relevant to the submitted claim.

The system first searches for existing fact checks using Google's Fact Check Tools API.

When usable fact check evidence is unavailable, FAÍCT uses Brave Search to retrieve additional web evidence.

The retrieved evidence is then filtered, scored, and ranked before being supplied to the AI analysis service.

## Trusted Source Filtering

FAÍCT evaluates general web search results using configured trusted source rules.

These rules include recognized government, educational, and military domain suffixes, such as:

- `.gov`
- `.edu`
- `.mil`

The system also maintains a list of additional trusted domains associated with recognized scientific, medical, news, and fact checking organizations.

A trusted source classification indicates that the source satisfies FAÍCT's selection rules. It does not guarantee that every statement published by that source is accurate.

## Topic-Aware Source Ranking

Certain sources receive additional priority based on the topic assigned to the submitted claim.

For example, financial aid claims may prioritize information from:

- [Federal Student Aid](https://studentaid.gov/)
- [Old Dominion University](https://www.odu.edu/)

When evidence from these sources is retrieved and satisfies the relevance requirements, FAÍCT ranks it ahead of other retained evidence.

This allows the system to prioritize sources that are particularly appropriate for the claim's topic.

## Understanding Evidence Relevance

FAÍCT assigns retrieved evidence a relevance score between **0.00 and 1.00**.

The score is calculated using the proportion of distinct meaningful claim terms that appear in the evidence title or excerpt. Common stop words are excluded from the calculation.

For example, if four out of five meaningful claim terms appear in an evidence item's title or excerpt, its relevance score would be 0.80.

The system applies the following evidence processing rules:

- Evidence with a relevance score below 0.20 is excluded from analysis.
- Evidence scoring 0.20 or higher remains eligible for consideration.
- Topic specific priority sources are ranked ahead of other retained sources.
- Evidence is ordered by descending relevance within each source priority group.
- No more than five retained evidence items are supplied to AI analysis.

A higher relevance score indicates that the evidence relates more closely to the submitted claim.

However, relevance does not independently establish factual accuracy or indicate whether the evidence supports or contradicts the claim.

## Evidence Relevance Versus Confidence

Evidence relevance and assessment confidence represent different aspects of the verification process.

| Measurement | Meaning |
| --- | --- |
| Evidence Relevance | How closely an individual source relates to the submitted claim. |
| Confidence Score | The system's estimated confidence in its final assessment. |
| Credibility Verdict | Whether the available evidence supports, contradicts, or is insufficient to verify the claim. |

A source may be highly relevant while directly contradicting the submitted claim.

Similarly, a high confidence score does not represent a statistically validated probability that the assessment is correct.

## Example: Financial Aid Verification

Consider the following claim:

> If I withdraw from one college class, I will automatically lose all of my financial aid.

FAÍCT may classify the claim as related to financial aid and identify conditions that affect its interpretation.

The system may prioritize official university and federal financial aid sources when those sources are retrieved and satisfy the relevance requirements.

The user can review the supporting evidence to investigate factors such as:

- Current enrollment status.
- Remaining credit hours after withdrawing.
- Financial aid award requirements.
- Applicable withdrawal or refund deadlines.

Although the available evidence may contradict the general claim, additional information may still be required to determine how the policies apply to an individual student's circumstances.

## Reviewing the Evidence

Users should review the supporting evidence alongside the credibility verdict and explanation.

An evidence source may:

- Support the submitted claim.
- Contradict the submitted claim.
- Provide relevant background information.
- Identify conditions that affect the claim.
- Contain insufficient information to establish a conclusion.

Users should open the original sources when additional information or clarification is needed.

## When Evidence Is Unavailable

If FAÍCT cannot locate enough relevant evidence, the system returns an **Unable to verify** verdict.

If all configured evidence retrieval services fail, the system displays:

> Evidence sources are temporarily unavailable.

These situations are different. Insufficient evidence does not establish that a claim is false, and an external service failure does not establish that relevant evidence does not exist.

See [Troubleshooting](Troubleshooting) for additional information.

## Reviewing Previously Saved Evidence

FAÍCT saves the retained evidence associated with completed verifications.

Users can reopen a saved verification to review:

- The original submitted claim.
- The credibility verdict and confidence score.
- The verification explanation.
- Saved evidence sources.
- Calculated evidence relevance scores.

The saved verification reflects the evidence and assessment recorded at the time of the original analysis.

See [Viewing a Saved Verification](Viewing-a-Saved-Verification) for additional instructions.

## Limitations

FAÍCT assists users with locating and evaluating evidence but does not replace independent research, human judgment, or official institutional guidance.

Students should review authoritative sources and consult appropriate university representatives before making consequential academic or financial decisions.

## Related Pages

- [Submitting a Claim](Submitting-a-Claim)
- [Understanding Your Results](Understanding-Your-Results)
- [Viewing a Saved Verification](Viewing-a-Saved-Verification)
- [Troubleshooting](Troubleshooting)
- [Glossary & Definitions](Glossary-and-Definitions)
