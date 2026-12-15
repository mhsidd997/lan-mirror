# LanMirror — Third-Party Dependencies

## 1. Purpose

This document tracks third-party libraries, packages, frameworks, tools, and other external components used or evaluated by LanMirror.

The purpose is to:

- Maintain visibility into external dependencies.
- Record dependency versions and licenses.
- Track attribution and license obligations.
- Evaluate dependency maintenance and security.
- Avoid unnecessary packages.
- Support responsible dependency updates.

**Document Status:** Initial Dependency Register — No Third-Party Runtime Dependencies Approved Yet

## 2. Dependency Management Principles

LanMirror follows these principles when selecting external dependencies.

### 2.1 Minimum Dependencies

Only introduce dependencies that provide a clear technical benefit.

Avoid packages that duplicate functionality already available through the .NET ecosystem, Android platform APIs, or browser APIs.

### 2.2 Established and Maintained Libraries

Prefer libraries that have:

- Active maintenance.
- Documented APIs.
- Established usage.
- Clear licensing.
- Appropriate security practices.

### 2.3 License Compatibility

Review the license of every third-party dependency before introducing it.

Confirm that its license permits the intended personal project use and public source-code distribution.

Record applicable attribution and redistribution requirements.

### 2.4 Version Management

- Use explicit dependency versions.
- Avoid unnecessary floating package versions.
- Review release notes before upgrading.
- Test application functionality after dependency updates.
- Keep dependency references consistent across projects.

### 2.5 Security Review

Before adding a dependency, evaluate:

- Known security vulnerabilities.
- Maintenance status.
- Package ownership and source.
- Transitive dependencies.
- Required permissions.
- Network and data-handling behavior.

## 3. Current Dependency Inventory

At the time of repository initialization, no third-party runtime libraries or external packages have been approved or added to the application.

| Component | Package / Library | Version | License | Status |
|---|---|---|---|---|
| WebRTC Engine | Not selected | TBD | TBD | Under evaluation |
| .NET Networking | Not selected | TBD | TBD | Not required yet |
| Additional Libraries | None approved | — | — | Not applicable |

No dependency should be marked as integrated until it has