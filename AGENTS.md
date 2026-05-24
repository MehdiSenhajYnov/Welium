# Welium Agent Guidelines

This repository is the Welium fork of Helium.

- Work on Welium, not upstream Helium.
- Do not push to `imputnet/helium` or open automated PRs against upstream.
- Keep changes compatible with upstream patch syncing unless a deliberate fork
  decision says otherwise.
- Prefer product-facing rebranding over broad internal renames until patch
  application has been validated.
- Preserve upstream copyright notices for inherited code. Use Welium copyright
  only for new Welium-authored files or generated product branding.
- Run the local lint and i18n checks before handing off changes when possible.
