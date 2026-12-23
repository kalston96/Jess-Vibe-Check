# Security

Used by Codex and Claude when they review a change.

## What must stay true
- The questionnaire is one HTML file with no accounts, no server and no tracking.
- Answers stay on the page until the visitor copies them.
- Only Google Fonts loads from another site.
- No keys, passwords or tokens in code, docs, logs or commit messages.

## Where to look
- `index.html`: how typed answers are shown. They must go on the page as text, not HTML.
- `preview/index.html`: the inquiry form must not send anything while the site is a draft.
- New outside scripts, images or fonts in either page.

## Severity
- **Critical:** visitor answers leaving the page, or private client details published.
- **High:** a new outside script, or typed text running as code.
- **Lower:** a missing safety attribute on an ordinary link.

## Out of scope
The design choices themselves. Those belong to the client.
