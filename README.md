# csta-labs

This repository is part of the Confluent organization on GitHub.
It is public, but contributions are accepted from Confluent CSTA team members only.

Please see the LICENSE file for contribution terms.
Please see the CHANGELOG.md for details of recent updates.

## About

`csta-labs` is a shared home for reusable technical artifacts from the Confluent Customer Success Technical Architects (CSTA) team: demos, examples, proofs of concept, scripts, utilities, and implementation patterns built with existing Confluent product capabilities.

## Disclaimer

Everything in this repository is provided **as-is**, as community examples for learning and adaptation.

- Contents are **not** Confluent products or services.
- They carry no formal product support, no production-readiness guarantee, and are not covered by any support contract.
- Review, test, and harden anything here before using it in your own environment.

For official product documentation, see [docs.confluent.io](https://docs.confluent.io). For product support, use the [Confluent Support portal](https://support.confluent.io) under your support plan. Please do not file product support requests as issues in this repository.

## Repository layout

- [`examples/`](examples): demos, proofs of concept, and code samples to read, run, and adapt
- [`tools/`](tools): scripts and utilities you run as-is
- [`patterns/`](patterns): implementation patterns and technical ideas, mostly write-ups

Each artifact lives in its own self-contained directory under one of these. Every artifact includes a `README.md`, based on [`ARTIFACT_TEMPLATE.md`](ARTIFACT_TEMPLATE.md), covering:

- what it does
- prerequisites, including required Confluent products and versions
- setup and usage instructions
- dependencies
- known limitations

## Contributing

This repository accepts contributions from Confluent CSTA team members only. Pull requests from anyone outside the team will not be accepted.

Contributions are licensed under the [Apache License 2.0](LICENSE) (see Section 5 of the license). Make sure you have the right to publish what you submit, and credit any code you did not write.

1. Open an issue or pull request describing the artifact: its purpose, prerequisites, usage, dependencies, and limitations.
2. Add the artifact in its own directory under `examples/`, `tools/`, or `patterns/`, with a `README.md` based on `ARTIFACT_TEMPLATE.md`.
3. Do not include credentials, secrets, personal data, or other non-public information. Use placeholders and synthetic data in examples.
4. Add tests where they apply.

The Confluent CSTA team maintains this repository and reviews contributions before merging. Maintenance is best-effort, so outdated or unmaintained artifacts may be archived. We do not provide community support.
