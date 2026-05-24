# Contributing to Welium

Welium is a Chromium patchset forked from Helium. Keep changes focused,
reviewable, and easy to rebase onto upstream.

## Before You Start

- Search existing issues before opening a new one.
- For non-trivial changes, open or reference an issue that explains the problem.
- Be clear about whether a change is Welium-specific or intended to stay close
  to upstream Helium.
- Do not submit generated code or AI-assisted changes that you do not
  understand and cannot maintain.

## Working With Patches

Most browser changes are maintained as quilt patches applied on top of
Chromium.

- Avoid editing files in `patches/` by hand unless the change is mechanical or
  you know how the patch applies.
- Prefer making changes in a Chromium source tree, refreshing the affected
  patch, and then validating the series.
- Keep patch ordering and vendor grouping intact unless there is a concrete
  reason to move a patch.
- Internal `helium` names may remain while Welium tracks upstream closely.
  Rename internals only when the benefit is worth the merge cost.

Typical platform workflow:

1. Load the platform development environment.
1. Merge the patch series into the Chromium tree.
1. Use `quilt` in the Chromium source tree to create or edit a patch.
1. Refresh patches after changes.
1. Unmerge the series, validate, and commit.

## Code Style

- Follow Chromium style and existing local patterns.
- Keep changes small enough to review.
- Add tests or validation when changing shared tooling, i18n generation, patch
  ordering, or product branding.
- Preserve inherited upstream copyright headers. Use Welium copyright for new
  Welium-authored files.

## Commit Style

Use a specific scope before the colon and a concrete change summary after it.

Good examples:

```text
welium/branding: update product logo assets
i18n: regenerate Welium source strings
deps: update ublock to 1.70.0
merge: update to chromium 146.0.7680.75
```

Avoid generic scopes like `feat`, `fix`, or `chore` when a real area name is
available.

## Pull Requests

Before opening a pull request:

- Make sure the branch is rebased on `main`.
- Explain what changed and why.
- Mention which checks or platform builds you ran.
- Include screenshots or video for visible UI changes.

## Licensing

By contributing to Welium, you agree that your changes will be licensed under
the repository's existing licensing terms.
