# EXP-04 — Anonymization interest modal in application

## Intent

Open a short, accessible modal survey from each case-study field so applicants can indicate what kinds of project information they would want to hide.

## Product behavior

- Clicking `Oznacz fragment do anonimizacji` opens the modal from any of the five case-study fields, for every candidate persona and each of up to three case studies.
- Explain in the modal: `Ta funkcjonalność nie jest jeszcze dostępna, ale pracujemy nad nią.` Add the invitation copy requested by the user.
- Show a looping animated example that highlights `+200 mln GMV` and then replaces it with `kilkukrotnego wzrostu GMV`; respect reduced-motion preferences.
- Ask `Co chcesz ukryć w opisie projektu?` and provide unframed checkboxes for project name, client name, metrics and numbers, project results, product/service name, tools/technologies, processes/methods, team names/roles, budget/contract value, and dates/schedule/location.
- Add `Inne przykłady` as a checkbox. Reveal a half-height optional text area only while it is checked.
- Keep selections and text only in the current page state. Do not submit or persist survey answers, add analytics, transmit data, or implement anonymization.
- Clicking `Gotowe` replaces the survey content with a thank-you screen titled `Dziękujemy za pomoc!`, followed by `Od nas trzy pro tipy na czas, kiedy jeszcze pracujemy nad anonimizatorem:`. The first tip says `dla pracodawców liczy się: co zrobiłeś`; the last refers to `wyzwania podczas pracy nad projektem`.
- If at least one checkbox is selected or optional text is entered, closing the dialog hides all five field-level anonymization actions for the current form session. Closing without a response leaves the actions available.
- Preserve the existing candidate-only route, offer preview, answer validation, profile CV behavior, draft behavior, case-study data and application submission flow.

## Acceptance notes

- The modal is keyboard accessible and closes through its close control, Escape and `Gotowe`.
- All five field-level actions open the same modal and provide the corresponding selected text when present.
- The previous section-level CTA and its helper text remain absent from the application screen.
- `Gotowe` displays the thank-you screen and its three tips; its close action returns to the application.
- After a response, closing the dialog removes all five anonymization actions; with no response, the actions remain.
- EXP-04 remains unexecuted; this prototype does not produce demand metrics.

## Verification record

Automated tests were not run for this task. Preview review should verify modal copy, animation, checkbox interaction, the conditional optional field and that application data remains unmodified.
