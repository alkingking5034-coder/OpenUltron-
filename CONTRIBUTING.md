# Contributing to JARVIS Desktop

The maintainer for this distribution is [@alkingking5034-coder](https://github.com/alkingking5034-coder). Target the main branch in this repository when proposing changes to JARVIS. The upstream repository has a separate review process.

## Development

Start from this repository’s main branch. Use a feature branch for your changes. Follow the setup in [README.md](README.md). The Arabic desk runs through the ultron.desk_app module. Internal module names are retained so existing user profiles stay readable.

Run the focused tests from the repository root with uv, Node.js and a disposable user profile.

    uv run --locked --extra server --with pytest --with socksio==1.0.0 python -m pytest -q tests/test_jarvis_desk.py tests/test_desk_pc.py tests/test_desk_vault.py
    node --test tests/desk-voice.test.mjs tests/desk-speech.test.mjs

Describe what changed and how you verified it. Keep local settings, account data, access keys and build outputs out of Git. Report security concerns using [SECURITY.md](SECURITY.md).

## Windows packages

Build with [scripts/build-windows-release.ps1](scripts/build-windows-release.ps1). Run Check JARVIS.cmd in the extracted package and test audio, accounts and device controls on a Windows machine before publishing. Building locally does not publish a release.

Preserve the license, notices, voice credits and existing attribution. Document modifications in [CHANGES-FORK.md](CHANGES-FORK.md). The [archived contributor guide](OPENULTRON-CONTRIBUTING.md) applies to the earlier project.
