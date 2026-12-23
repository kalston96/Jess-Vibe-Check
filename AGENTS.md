# Instructions for Codex

Codex is the independent reviewer here; Claude writes the code. What it does and how it works are in `README.md`. The questionnaire is `index.html` and the draft site is `preview/index.html`. Security rules are in `SECURITY.md`.

Checks: none yet.

## Code Review Rules

Treat these as P0:
- Anything that sends, saves or tracks a visitor's answers. The page promises that nothing is sent anywhere.
- A secret or private client detail in this public repo, such as a phone number, home address or unpublished price.

Treat these as P1:
- Answers missing, wrong or out of order in the copied text.
- The copy button failing with no fallback, or a control that cannot be used on a phone or with a keyboard.
- Unreadable text in light or dark mode.
- The draft site stating reviews, awards, prices or results that are not marked as a placeholder.

How to report:
- Report every P0 and P1 problem in the first review, each with the input or state that triggers it. Claude fixes them in one pass, so a problem held back costs another round.
- On a later review, check that earlier findings are really fixed, then look only at what changed.
- Also flag a README, plan or pull request text that no longer matches the code.
- Skip style and wording preferences.
- There are no automated tests. Say which phone width and browser behavior you reasoned about.
