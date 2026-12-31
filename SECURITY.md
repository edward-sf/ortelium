# Security Policy

Ortelium runs entirely in the browser and keeps a worldbuilder's maps, which are often unpublished work, in the browser's own storage and in files they download. A flaw that sends a map or any usage data off the user's machine, that lets a world file received from someone else run code or reach the network, or that damages a saved map is a security issue.

## Supported Versions

During pre-`v1.0.0` development, security fixes for `Ortelium` reach `main` through pull requests like any change and ship in the next minor or patch release. Once `v1.0.0` is released, security patches will be supported for the latest `v1.x` release line.

## Reporting a Vulnerability

**Please do not report security vulnerabilities via public GitHub Issues.**

Instead, please report them privately using **GitHub Private Vulnerability Reporting** (under the repository's **Security** tab -> **Report a vulnerability**) or by contacting the maintainer directly.

Please include:
- A clear description of the vulnerability and affected component(s).
- Steps to reproduce or a minimal proof-of-concept.
- Potential security impact (e.g., data exposure, privilege escalation, secret disclosure).

You can expect an initial acknowledgment within **48 hours** and a remediation timeline once reproduced.

## Core Security Invariants in Scope

- **Maps stay in the browser:** Ortelium requests only its own files from its own host, and no map data or usage data leaves the browser. The `Content-Security-Policy` header sent with every file and a test that fails on any request to another origin enforce it (`AGENTS.md` invariant 6).
- **A world file is data, never code:** opening a world file, whoever made it, cannot run script, make a network request or alter any other map. Storage validates the file against the saved format before using any of it, and refuses one that does not match (invariant 4).
- **A failure does not damage a map:** a generation, an edit or a save that fails leaves the stored map as it was (invariant 5).
- **Secrets:** no credential is committed to the repository. Ortelium needs none to build or run. Publishing needs one, a Cloudflare API token, kept as a secret of a GitHub environment that only `main` can use.
- **Synthetic test data:** tests and fixtures contain only generated maps, never a real person's work or details.
