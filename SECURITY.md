# Security Policy

## Supported versions
Security fixes are considered for the latest state of the default branch. Older snapshots may not receive updates.

## Reporting a vulnerability
Please do not publish exploit details, credentials, personal data, or a proof-of-concept that could harm users in a public issue.

Use GitHub's private vulnerability reporting / Security Advisory feature for this repository if it is enabled. Otherwise, contact the repository owner privately through GitHub and include:
- A concise description of the issue and its potential impact.
- The affected file, component, or version.
- Reproduction steps that are safe to share.
- A suggested mitigation, if known.

Please allow reasonable time to investigate and prepare a fix before public disclosure.

## Secret handling
Never commit API keys, tokens, passwords, private datasets, or production credentials. If a secret is exposed, revoke or rotate it immediately; deleting it from the latest commit alone is not sufficient.
