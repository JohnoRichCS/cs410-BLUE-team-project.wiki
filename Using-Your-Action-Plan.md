
**Authors:** Anthony Oliphant Jr, Shaavon Farrow, Johnovon Richards, Colby Scroggins, Patrick Cunanan, Mohumed Shemson

# Using Your Action Plan

The **Your Next Steps** section appears below the supporting evidence on the results page.

<img width="814" height="455" alt="image" src="https://github.com/user-attachments/assets/4d42d25a-8946-4056-bc45-53bd93fcbf92" />


This feature provides a checklist of recommended actions and information to verify after FAÍCT analyzes a claim.

The Action Plan is intended to help users continue their verification process and does not replace official guidance or professional advice.

## Viewing Your Next Steps

1. Open the FAÍCT Dashboard.
2. Enter a claim in the text input field.
3. Click **Analyze Claim**.
4. Review the credibility verdict, explanation, and supporting evidence.
5. Scroll down to the **Your Next Steps** section.

FAÍCT displays recommended actions based on the claim and additional context identified during analysis.

For example, when evaluating a financial aid claim, the checklist may include:

- Reviewing official university policies.
- Confirming the type of financial aid received.
- Checking enrollment status after withdrawing from a course.
- Reviewing withdrawal deadlines.
- Confirming satisfactory academic progress requirements.
- Consulting an official or reliable primary source.

The recommended actions may vary depending on the submitted claim.

## Completing Your Checklist

Users can track which recommended actions they have completed.

To update the checklist:

1. Locate the **Your Next Steps** section.
2. Select the checkbox beside a completed action.
3. Clear a checkbox to mark an action as incomplete.
4. Review the completion counter beneath the checklist.

The completion counter indicates how many checklist items are currently selected.

For example:

> 3 of 7 steps completed

Checking an item indicates that the user has completed that action. It does not establish that the original claim is true or that a particular policy applies to the user.

## Saving Checklist Progress

To save your progress:

1. Select the appropriate checklist items.
2. Click **Save Checklist**.
3. Confirm that the following message appears:

> Checklist saved successfully!

The checklist progress is currently saved in the user's browser using local storage.

It is not stored in the FAÍCT SQLite submission database and may not transfer between different browsers or devices.

Users should avoid clearing their browser storage if they want to retain their saved checklist progress.

## Providing Feedback

FAÍCT also allows users to provide feedback about the verification result.

To submit feedback:

1. Scroll to **Was this analysis accurate?**
2. Click **Yes** or **No**.
3. Review the confirmation message displayed below the feedback controls.

For example, selecting Yes may display:

> Thank you! Your "Yes" feedback was saved in this browser.

Feedback is currently stored in the browser.

The current implementation does not send feedback to the backend database or use submitted feedback to retrain the AI model.

## Understanding the Action Plan's Limitations

The Action Plan provides recommended next steps based on the information identified during verification.

However, users should understand the following limitations:

- Checklist completion does not change the credibility verdict.
- Completing an action does not automatically verify the claim.
- Saved checklist progress is stored in the browser rather than the SQLite database.
- Feedback is stored locally and is not currently submitted to the development team through a backend service.
- Recommendations may not address every condition relevant to an individual's circumstances.
- Official institutional or professional guidance should be consulted before making consequential decisions.

## Example: Financial Aid Verification

Consider the following claim:

> Will withdrawing from one class cancel all of my financial aid?

FAÍCT evaluates the claim against retrieved evidence and identifies information that may affect the conclusion.

After reviewing the results, the student can use the Action Plan to investigate:

1. Their institution's withdrawal policies.
2. The types of financial aid they receive.
3. Their remaining enrolled credit hours.
4. Applicable withdrawal deadlines.
5. Satisfactory academic progress requirements.

The student can mark each action as completed and save the checklist.

FAÍCT helps organize the investigation but does not independently determine the student's final financial aid eligibility.

## Related Pages

- [Submitting a Claim](Submitting-a-Claim)
- [Understanding Your Results](Understanding-Your-Results)
- [Reviewing Supporting Evidence](Reviewing-Supporting-Evidence)
- [Viewing Your History](Viewing-Your-History)
- [Viewing a Saved Verification](Viewing-a-Saved-Verification)
- [Troubleshooting](Troubleshooting)
