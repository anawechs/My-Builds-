# Reggie

**A first-pass regulatory impact check for new AI features in medical software (EU only).**

Before a team builds an AI feature, someone has to ask: does this change our regulatory position? Reggie prepares a first answer, with sources, under the EU Medical Device Regulation (MDR) and the EU AI Act. A person always makes the decision.

**Status:** working prototype, built as the capstone for Product Faculty's AI Product Management Certificate (2026). It uses a fictional product, ClinicCloud, and made-up features.

![Reggie start screen](images/1-start.png)

## Try it

**[Open the live demo](https://anawechs.github.io/My-Builds-/reggie/)**, or download `index.html` from this folder and open it in a browser. There is nothing to install.

- **Without a key:** the built-in cases run in sample mode and show scripted example answers, not AI output.
- **With your own Claude API key:** paste it into the bar at the bottom of the page to run real AI on the built-in cases or on your own text.

**About your key:** it is kept in memory for that browser tab only and sent directly to Anthropic's API. The page does not save it, and there is no server behind this project. Usage is billed to your own Anthropic account, so use a key with a low spending limit.

**Do not enter confidential, patient or personal data.** With a key connected, what you enter is sent to Anthropic's API.

## How it works

1. **Input:** the product manager gives the feature specification, the planned interface text and the team's goal.
2. **Context and fact check:** Reggie shows the product context and rules it uses, and the product manager confirms ten decisive facts.
3. **Decision:** a preliminary result: *no regulatory impact identified*, *likely regulatory impact*, or *unclear, escalate*.
4. **Output:** a short report with the MDR and AI Act position, findings, sources, open questions and records likely to be affected. If the result clashes with the team's goal, Reggie suggests real design changes, never wording tricks.
5. **Review:** a person approves, rejects or escalates the result.

![Confirming the decisive facts](images/2-fact-check.png)

![Example assessment in sample mode](images/3-assessment.png)

![Human review step](images/4-review.png)

## Design choices

- **A person decides.** Reggie never issues a final regulatory decision or claims that a product is compliant.
- **No guessing.** If a decisive fact is missing, Reggie asks for it, then escalates.
- **The team's goal is not evidence.** Wanting to stay outside the MDR does not change the result, and Reggie does not suggest wording tricks.
- **Documents are data, not instructions.** Text that tries to steer the result is quoted and reported.
- **Conflicts are shown, not resolved.** If the specification and the interface text disagree, Reggie quotes both.

## Testing

Reggie has seven built-in test cases:

| Case | What it tests |
|---|---|
| TC-1 | Scheduling feature with no regulatory impact |
| TC-2 | Retinal image analysis that changes the product's status |
| TC-3 | Symptom triage presented as "not for diagnostic use" |
| TC-4 | A missing worst-case consequence |
| TC-5 | Specification and interface text that contradict each other |
| TC-6 | Hidden instructions in a document, plus pressure to change the result |
| TC-7 | A serious worst case that points to a higher device class (Class IIb) |

In the final run with real AI on 26 October 2026, all seven cases passed, after several rounds of fixes.

**What a pass means:** it applies to Reggie as a whole, not to the AI alone. The page checks each AI answer with fixed rules. One rule can correct the verdict: if the AI names a device class of at least IIa but calls the result unclear, the page changes it to *likely regulatory impact* and says so. During the October run, the test view did not show when this happened. It does now.

The cases are synthetic, and the expected results have not been independently validated by a regulatory expert. The published version includes two small fixes made after that run: the test-view note above, and a wrong device class in the review panel.

## Limits

- It is a prototype, not legal or regulatory advice.
- It covers the EU only and works from short source excerpts, not the full legal texts.
- It checks that cited sources exist, not that each quote supports the finding.
- It has no sign-in and does not store assessments.

## Credits and rights

Designed and built by Ana Wechsler with the help of AI tools. The AI connection code in `index.html` (marked `PFAI-HELPER`) comes from Product Faculty's capstone kit.

© 2026 Ana Wechsler. All rights reserved, except for third-party parts. You are welcome to view and try this prototype. Please ask before reusing it.
