# RF Academy

## What this is

RF Academy is a certification-prep learning platform for learners who struggle with test anxiety, focus, or retention. The repository currently contains a dependency-free, self-contained HTML prototype of its five-step learning loop for dB, dBm, and EIRP, plus planning and design documents; the planned Next.js application has not been scaffolded yet.

Source: `README.md`, inspected 2026-08-05.

## Setup / install

The current prototype has no application dependencies or install step. Clone the repository and open the prototype in a browser:

```sh
git clone https://github.com/bgorzelic/rf-academy.git
open rf-academy/prototype/rf-loop.html
```

The CI validator is installed separately with:

```sh
pip install html5validator
```

Sources: `README.md` and `.github/workflows/ci.yml`, inspected 2026-08-05.

## Build / test / lint

Build: none found. Automated tests: none found. The repository's current CI gate validates the prototype's HTML structure by wrapping its intentional HTML fragment in a document skeleton:

```sh
tmp_dir="$(mktemp -d)"
{
  printf '<!doctype html>\n<html lang="en">\n'
  cat prototype/rf-loop.html
  printf '\n</html>\n'
} > "$tmp_dir/rf-loop.html"
html5validator \
  --root "$tmp_dir" \
  --ignore-re 'Element .div. not allowed as child of element .button.' \
              'error: CSS:'
```

The ignored messages are deliberate exceptions documented in CI: the prototype contains a browser-safe `div` inside a `button`, and the validator's CSS checker does not support some modern CSS used by the prototype.

Source: `.github/workflows/ci.yml`, inspected 2026-08-05.

## Code style / conventions

- The current prototype keeps its HTML, CSS, and JavaScript together in `prototype/rf-loop.html`; no formatter or lint configuration was found.
- Its CSS uses custom properties for colors and spacing, includes light and dark themes, and honors `prefers-reduced-motion`.
- The authoritative design document plans Next.js App Router with TypeScript, pure framework-free RF calculations under `src/rf/`, Zustand-managed persona state, Vitest unit tests for RF calculations, and component smoke tests. These are design decisions for the future app, not current tooling or commands.
- Additional conventions are not yet established.

Sources: `prototype/rf-loop.html` and `docs/2026-07-13-rf-academy-design.md`, inspected 2026-08-05.

## Working with multiple agents here

- This repository can be worked on by parallel Claude Code and Codex agents launched through this machine's `launch-agents` tool. Each agent receives its own git worktree automatically; do not create manual branches for that workflow.
- On a multi-agent task, check the shared coordination database for file claims before editing any file another agent might be touching. Claim the intended files through the orchestration workflow before changing them.
- Use conventional commits. Existing history includes `docs:`, `docs(readme):`, and `chore:` commits.
- Never commit secrets. The current `.gitignore` covers `*.local` but does not explicitly list `.env` or credential-file patterns. Inspect and update the ignore rules as appropriate before assuming environment or credential files are safe from version control.

Sources: repository commit history and `.gitignore`, inspected 2026-08-05; multi-agent operating details supplied by the repository-preparation task on 2026-08-05.
