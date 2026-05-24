<div align="center">
    <img src="resources/branding/app_icon/raw.png"
        title="Welium" alt="Welium logo" width="120" />
    <h1>Welium</h1>
    <p>
        A Chromium-based browser forked from Helium.
        <br>
        Privacy-first defaults, unbiased ad-blocking, and a clean base for local development.
    </p>
    <a href="https://github.com/MehdiSenhajYnov/Welium">
        github.com/MehdiSenhajYnov/Welium
    </a>
</div>

## Status
Welium is a fork of [imputnet/helium](https://github.com/imputnet/helium).
This repository contains the shared Chromium patchset, resources, i18n files,
and development tooling.

No official Welium binary releases are published yet. Until platform packaging
repositories are forked, use the upstream Helium build documentation as a
reference and replace upstream paths with this repository where appropriate.

Some internal identifiers still use the original `helium` namespace or paths.
They are intentionally kept for now to reduce merge risk while tracking
upstream. Product-facing strings, Chromium branding, version text, protocol
text, and documentation are branded as Welium.

## Development
This repository is designed to be used with platform-specific packaging and
Chromium build trees. The upstream platform repositories remain the best build
reference until Welium-specific platform repositories exist:

- [Helium for macOS](https://github.com/imputnet/helium-macos)
- [Helium for Linux](https://github.com/imputnet/helium-linux)
- [Helium for Windows](https://github.com/imputnet/helium-windows)

The local Git remotes are expected to be:

- `origin`: `https://github.com/MehdiSenhajYnov/Welium.git`
- `upstream`: `https://github.com/imputnet/helium.git`

Use `upstream` only for pulling upstream changes. Do not push to upstream.

## Fork Notes
See [FORK.md](FORK.md) for the current fork setup, what has been renamed, and
what still needs a dedicated Welium replacement before production releases.

## Contributing
Before contributing to Welium, read [CONTRIBUTING.md](CONTRIBUTING.md).

## Credits
[The Chromium Project](https://www.chromium.org/) is at the core of this
browser. This repository is based on
[Helium](https://github.com/imputnet/helium), which itself is based on
[ungoogled-chromium](https://github.com/ungoogled-software/ungoogled-chromium).

Welium also carries patches originally sourced or adapted from other open
source Chromium browsers:

- [Inox patchset](https://github.com/gcarq/inox-patchset)
- [Debian](https://tracker.debian.org/pkg/chromium-browser)
- [Bromite](https://github.com/bromite/bromite)
- [Iridium Browser](https://iridiumbrowser.de/)
- [Brave](https://github.com/brave/brave-core)

## License
This fork keeps the upstream licensing model. Code, patches, modified portions
of imported code or patches, and other original project content are licensed
under GPL-3.0. See [LICENSE](LICENSE).

Imported content keeps its original license. For example, unmodified
ungoogled-chromium content remains under the
[BSD 3-Clause license](LICENSE.ungoogled_chromium).
