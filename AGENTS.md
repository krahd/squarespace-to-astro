# squarespace-to-astro — contributor instructions

Read [STATUS.md](STATUS.md) and the relevant implementation before editing. Search call sites before changing CLI commands, flags, output formats, generated Astro structure, asset manifests, redirect generation, auth handling, or release tooling. Preserve unrelated work.

- Do not commit secrets, credentials, tokens, private keys, local environment files, browser storage-state files, generated site output, release artefacts, or generated sensitive data.
- Preserve existing CLI flags and user-visible workflows unless explicitly asked to change them.

## Project

- Purpose: Python CLI for extracting content from Squarespace and generating editable Astro projects.
- Supported external interface: the `s2a` CLI.
- Main workflows: probe, crawl, auth-browser, import-xml, generate-astro, migrate.
- Distribution: source install, standalone binary bundles, and Homebrew tap publication.
- Python modules under `src/s2a/` are primarily implementation details unless documented otherwise.

### Important paths

- `README.md`: repository entry point.
- `STATUS.md`: complete current project status report; mandatory upkeep.
- `USER_GUIDE.md`: end-user installation and migration workflow.
- `CONTRIBUTING.md`: contributor setup and PR expectations.
- `DEVELOPMENT.md`: architecture, testing, and distribution tooling.
- `RELEASE.md`: versioning, tagging, binary publishing, and Homebrew tap publication.
- `CHANGELOG.md`: release history.
- `src/s2a/cli.py`: CLI entry point and command definitions.
- `src/s2a/extract/`: HTTP crawling, browser auth, XML import, and asset handling.
- `src/s2a/normalize/`: reports and data normalisation.
- `src/s2a/generate/`: Astro project and redirect generation.
- `tests/`: CLI, generator, auth, XML, asset, redirect, runtime, fixture, and generated-site tests.
- `scripts/build_binary_release.py`: PyInstaller bundle builder.
- `scripts/render_homebrew_formula.py`: Homebrew formula renderer.
- `.github/workflows/`: CI and release workflows.

### Safety invariants

- Do not leak browser-authenticated storage-state files or credentials.
- Preserve confirmation prompts and user control for asset downloads where present.
- Preserve route-based asset naming and manifest compatibility unless explicitly changing the format.
- Keep generated-site output directories and release artefacts out of source control unless intentionally tracked.
- Do not break existing CLI flags without explicit instruction and documentation.
- Generated Astro sites should remain buildable under the documented validation workflow.

## Validation

Typical validation commands:

```bash
python -m pytest -q
python scripts/build_binary_release.py
```

For development setup:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e .[dev]
python -m playwright install chromium
```

Run the narrowest relevant checks first. Record tests not run when relevant. Update `CHANGELOG.md` for user-visible changes when appropriate.

## Verification and status

Test changed behaviour, including failures. Start with the focused check and broaden for integration or release risk. Update affected documentation. Report changes, checks run and remaining risks concisely in British English.

Keep [STATUS.md](STATUS.md) current when behaviour, development instructions, risks, verification or next steps change. Record decisions and gaps in the current snapshot. Maintain relevant inline SVG diagrams and visually check labels and arrows. Update both the opening and closing `Last updated: YYYY-MM-DD HH:MM` lines together using Montevideo local time and the existing format.
