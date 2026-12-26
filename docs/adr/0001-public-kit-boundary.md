# Public kit boundary, canonical vocabulary, and privacy rules

`ezarr-stack` (MIT) evolves as the single public home for the v2 accessible media-stack kit — covering both `Docker` and `Android chroot` **Deployment Profiles**, the one-command **Launcher**, the local **Setup Wizard**, the secret-free **Starter Template**, and the encrypted **Portable Backup** (`.ezarr`) — strictly separated from any personal deployment repositories. All public v2 artifacts (`GLOSSARY.md`, specs, documentation, CLI, and **Setup Wizard** UI/errors) are canonical **English-only**, while media audio/subtitle language preferences remain configurable content options inside **Starter Templates**.

## Considered Options

- **Separate new public repository for the kit**: avoided fragmenting public identity and duplicating the sanitized ARM64/chroot runtime, `arr-stack`, `ezarrctl`, `ezarr-watchdog`, and CI already maintained in `ezarr-stack`.
- **Keep bilingual EN/ES docs and v1 CLI terminology (`--profile` for bundles, `component`, `192.168.1.10`)**: rejected because overloading "profile" across runtime platform and module bundle creates ambiguity, maintaining parallel translations slows v2 iteration, and RFC 5737 addresses cannot collide with real home LANs.
- **Allow encrypted secrets or app-state exceptions in git**: rejected for a public repository; any real credential, database, or `.ezarr` archive in public history is irreversible.

## Consequences

- **Major v2 evolution**: v2 aligns CLI flags and docs to `GLOSSARY.md` (`Deployment Profile`, `Module`, `Preset`, `Service`, `Guard`, `Watchdog`; optional deprecation alias for `--profile`), retires legacy `.es.md` translations and Spanish CLI copy on implementation, and keeps legacy IP camera surveillance (`camera` / `motion`) out of v1 kit **Modules**.
- **Zero-secrets and zero-PII boundary**: no **Secrets** (even encrypted), no real **App State**, no real `.ezarr` files, and no personal domains, LAN/Tailscale addresses, usernames, or private-repository provenance may enter git. Test suites must generate synthetic `.ezarr` fixtures dynamically in temporary directories using explicit dummy markers.
- **Documentation example policy**: examples and templates migrate from legacy `192.168.1.0/24` (`192.168.1.1`, `192.168.1.10`) to RFC 5737 documentation ranges (`192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`), `example.invalid`, and explicit placeholders (`CHANGE_ME`, `<...>`).
- **Mechanical enforcement**: privacy and **Sanitization** checks run both locally via mandatory `pre-commit` hooks and in CI (`tests/smoke.sh` and workflows).
