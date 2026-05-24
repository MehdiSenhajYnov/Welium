# Welium Fork Notes

Welium was initialized from the Helium browser patchset at
`imputnet/helium` and is configured for development from
`MehdiSenhajYnov/Welium`.

## Git Remotes

- `origin`: `https://github.com/MehdiSenhajYnov/Welium.git`
- `upstream`: `https://github.com/imputnet/helium.git`

The local `upstream` push URL is disabled so accidental pushes to Helium fail
early.

## Rebranding Scope

The fork currently renames the user-facing product surfaces to Welium:

- Chromium branding patch: product name, installer name, bundle id, and visible
  copyright owner.
- Browser UI strings and generated i18n sources.
- Chrome/Chromium name substitution output, including `welium://`.
- About/version display placeholders.
- Repository documentation and GitHub issue/PR templates.
- Branding assets under `resources/branding`.

## Intentionally Kept For Now

Some internal paths, patch group names, preferences, and component identifiers
still use `helium`. Keeping these names avoids unnecessary churn while the fork
is still tracking Helium closely. Rename them only when there is a concrete
reason, and validate patch application afterwards.

External component downloads in `deps.ini` still point at upstream Helium
artifacts, including onboarding and the uBlock fork. Fork or replace those
before treating Welium as an independent production browser.

## Next Steps

- Fork or create platform packaging repositories for macOS, Linux, and Windows.
- Decide on Welium services hosting and update service defaults.
- Replace upstream component artifacts in `deps.ini`.
- Configure signing, update channels, release automation, and binary release
  ownership.
- Run full patch application validation against a Chromium source tree before
  shipping binaries.
