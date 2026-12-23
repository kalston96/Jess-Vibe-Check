# Client website vibe check

A one-page, phone-friendly questionnaire I send a client before I touch their website. They tap **Keep**, **Tweak** or **Change** on each part of their current site, copy their picks, and text them back to me. Five minutes for them, and I start the redesign knowing what they actually care about.

This copy is the one I made for **JSKA Photography**, a family and wedding photographer. It's themed to her site (painted rust, blush and mustard, script lettering), so it feels like hers instead of a generic form.

**Live page:** https://kalston96.github.io/Jess-Vibe-Check/

**Draft site preview (for JSKA to review):** https://kalston96.github.io/Jess-Vibe-Check/preview/

![Screenshot of the vibe check on a phone](docs/screenshot.png)

## Why it works

- **It's a vibe check, not a survey.** Every question is optional and nothing locks them in. "Want some ideas?" boxes show color and lettering options only if they open them.
- **It talks about their site, not web jargon.** Each section says what's there now ("brush-stroke shapes behind photos, the butterfly...") so they don't have to go look.
- **No accounts, no backend, no data collected.** It's a single HTML file. Answers live in the page until the client hits **Copy my answers**, then they paste them into a text. Nothing is sent anywhere.
- **Works on any phone.** Big tap targets, dark mode, and a fallback that selects the text if copying is blocked.

## How it works

1. Each group of buttons has a `data-q` (an id) and a `data-label` (what shows up in the answers).
2. `data-single="1"` means pick one (Keep / Tweak / Change). Leave it off to allow several picks.
3. Every tap rebuilds the summary box at the bottom. The copy button puts that text on the clipboard.

That's the whole thing: plain HTML, CSS and about 40 lines of JavaScript. No build step.

## Make one for a new client

1. Click **Use this template** (or fork the repo), or just download `index.html`.
2. **Colors:** change the variables at the top of the `<style>` block (`--rust`, `--blush`, `--mustard`, `--bg`, `--fg`) to the client's colors. Update the swatches in "Your colors" to match.
3. **Fonts:** swap the Google Fonts link in `<head>` and the `--display`, `--body`, `--label` and `--script` variables.
4. **Header:** change "Hey Jess" and the headline to the client's name and business.
5. **Sections:** walk their site top to bottom and rewrite the rows in "Homepage", "Galleries" and "Other pages" to match what they actually have. Delete what doesn't apply.
6. **Wording:** search for "Kaseen" and put in your own name, and change the first line of the answers in the script ("Jess's website vibe check").
7. Turn on GitHub Pages (Settings > Pages > Deploy from a branch > `main` / root) and text them the link. The address is `https://<your-username>.github.io/<Repo-Name>/`, and the repo name part is case-sensitive.

## How changes are reviewed
When the owner opens a pull request, Codex reviews it using `AGENTS.md` and `SECURITY.md` (switched on in the owner's Codex account, not in this repo). Claude fixes what it finds, then Claude does one final review. The steps are in `CLAUDE.md`.

## License

MIT. Use it, change it, send it to your own clients.
