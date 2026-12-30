# LanMirror — Architecture Decision Records

## 1. Purpose

This document records important project and technical decisions made during LanMirror development.

Each decision explains the context, selected approach, consequences, and conditions under which it may be reconsidered.

The purpose is to:

- Maintain a consistent technical direction.
- Preserve the reasoning behind architectural choices.
- Avoid repeatedly revisiting previously settled decisions.
- Document trade-offs and technical constraints.
- Provide transparency for future contributors and project reviewers.

## 2. Decision Status Definitions

| Status | Meaning |
|---|---|
| Accepted | Decision approved for the project. |
| Proposed | Recommended approach awaiting implementation or validation. |
| Deprecated | Previously selected approach that has been replaced. |
| Superseded | Replaced by a newer decision. |

A proposed technical decision must not be treated as a proven implementation capability.

## 3. Decision Index

| ID | Decision | Status |
|---|---|---|
| ADR-001 | Personal Project Scope | Accepted |
| ADR-002 | C# as Primary Development Language | Accepted |
| ADR-003 | Local Network First, Internet Optional | Accepted |
| ADR-004 | Browser-Based TV Receiver | Accepted |
| ADR-005 | WebRTC for Media Streaming | Proposed |
| ADR-006 | Android MediaProjection for Screen Capture | Proposed |
| ADR-007 | Phone-Hosted Receiver and Local Signaling | Proposed |
| ADR-008 | Optional STUN and TURN Connectivity | Accepted |
| ADR-009 | Initial Target Platforms and Devices | Accepted |
| ADR-010 | No Cloud Dependency for Primary Casting | Accepted |
| ADR-011 | Privacy-First Screen Sharing | Accepted |
| ADR-012 | Personal Signed APK Distribution | Accepted |

---

## ADR-001: Personal Project Scope

**Status:** Accepted

### Context

LanMirror originated from the need to mirror Android devices to a Samsung television when built-in screen-mirroring functionality is unavailable or incompatible.

The project is intended for personal use and as a public engineering portfolio project.

It is not intended to become a commercial product or SaaS platform.

### Decision

Develop LanMirror as a publicly visible personal engineering project.

Prioritize:

- Solving the original device compatibility problem.
- Building a reliable working implementation.
- Learning and applying practical networking and Android development concepts.
- Maintaining professional engineering standards.
- Making the source code and development process publicly visible.

Commercial features, subscriptions, licensing systems, and business infrastructure are excluded.

### Consequences

Development effort can remain focused on technical feasibility, implementation quality, and device compatibility.

Project documentation and development practices should still be suitable for public review.

### Revisit Conditions

Only reconsider if the project purpose or ownership changes.

---

## ADR-002: C# as Primary Development Language

**Status:** Accepted

### Context

The project requires Android-specific functionality for screen capture, media encoding, network communication, and application lifecycle management.

C# is preferred to maintain consistency with the existing development experience and .NET ecosystem.

### Decision

Use C# as the primary programming language.

Use .NET MAUI as the preferred application framework for the Android sender.

Native Android APIs may be accessed through .NET Android bindings or platform-specific integration whenever required.

The receiver interface will use browser-native technologies:

- HTML
- CSS
- JavaScript

### Consequences

Most application logic and user-interface development can remain in C#.

Some platform-specific functionality will require Android API integration.

The browser receiver will remain a separate web-based component rather than being implemented as a C# UI.

### Revisit Conditions

Reconsider the application framework if technical limitations prevent reliable access to Android functionality or integration with the selected media engine.

---

## ADR-003: Local Network First, Internet Optional

**Status:** Accepted

### Context

The primary requirement is screen mirroring between devices connected to the same local network.

However, certain network configurations may benefit from internet-assisted connectivity.

### Decision

Adopt the following connectivity principle:

**Local Network First, Internet Optional.**

LanMirror must prioritize direct communication over the local network.

Internet connectivity may be used for optional connection establishment or fallback connectivity when technically necessary.

Internet availability must not be a requirement for ordinary same-network casting.

### Consequences

The connection architecture must support:

- Direct local-network communication.
- Local signaling.
- Internet-independent casting.
- Optional internet-assisted connectivity.

External services must not become mandatory dependencies for the primary casting workflow.

### Revisit Conditions

Reconsider the implementation details if network testing reveals additional connectivity requirements.

---

## ADR-004: Browser-Based TV Receiver

**Status:** Accepted

### Context

The initial receiver device is a Samsung T5300 Smart TV.

Installing a separate television application would introduce additional development and deployment complexity.

The television already provides a built-in web browser.

### Decision

Use a browser-based receiver as the initial TV implementation.

The Android application will provide the receiver webpage, which the television browser can access over the local network.

A dedicated Samsung Tizen application is not required for the initial implementation.

### Consequences

The initial project requires:

- A receiver web interface.
- Browser-based WebRTC support.
- Local webpage hosting.
- Compatibility testing against the Samsung TV browser.

The design remains dependent on the actual capabilities and restrictions of the target TV browser.

### Revisit Conditions

Reconsider the receiver architecture if the Samsung TV browser cannot reliably support the required connection, decoding, or playback capabilities.

A dedicated receiver application or external receiver device may then be evaluated.

---

## ADR-005: WebRTC for Media Streaming

**Status:** Proposed

### Context

LanMirror requires real-time screen transmission with reasonable latency and image quality.

Implementing a custom video transport protocol would introduce unnecessary complexity.

WebRTC provides an existing framework for real-time audio and video communication.

### Decision

Evaluate WebRTC as the primary media transport technology.

The intended design is direct media transmission between the Android sender and TV browser.

A native WebRTC implementation with suitable integration into the C# Android application is the preferred approach.

### Consequences

The implementation must evaluate:

- Android WebRTC library integration.
- Media capture and encoding compatibility.
- TV browser WebRTC compatibility.
- Supported video codecs.
- Connection establishment and recovery.
- Network performance and latency.

The final library and integration method must be selected after feasibility testing.

### Revisit Conditions

Reconsider the streaming technology if WebRTC integration or receiver compatibility proves impractical on the target devices.

---

## ADR-006: Android MediaProjection for Screen Capture

**Status:** Proposed

### Context

The Android sender needs to capture its display continuously.

A platform-supported screen-capture mechanism is preferable to custom or unsupported capture techniques.

### Decision

Use Android MediaProjection as the initial screen-capture approach.

Access the API through .NET Android platform integration.

Use appropriate Android media APIs and the selected WebRTC implementation for encoding and frame delivery.

### Consequences

The implementation must account for:

- Explicit user authorization.
- Android foreground-service requirements.
- Capture session lifecycle.
- Permission revocation.
- Battery and performance considerations.
- Protected-content restrictions.

Screen-capture functionality must comply with Android platform security requirements.

### Revisit Conditions

Reconsider only if platform compatibility or implementation constraints require an alternative supported approach.

---

## ADR-007: Phone-Hosted Receiver and Local Signaling

**Status:** Proposed

### Context

A separate receiver application or external server would introduce unnecessary infrastructure for the initial use case.

The Android device is already running the main application and can potentially host the resources required by the TV browser.

### Decision

Evaluate hosting the receiver webpage and signaling service directly on the Android device.

The proposed approach consists of:

**Local HTTP host:**
- Serves receiver HTML, CSS, and JavaScript files.
- Provides the TV browser with the receiver interface.

**Local WebSocket signaling service:**
- Exchanges WebRTC session descriptions.
- Exchanges ICE candidates.
- Coordinates connection state.

The TV browser accesses the receiver using a local network address.

### Consequences

The Android application becomes responsible for managing both the sender and receiver-hosting services.

The implementation must handle:

- Local IP address discovery.
- Port management.
- HTTP and WebSocket lifecycle.
- Device-to-device network accessibility.
- Browser security requirements.
- Application lifecycle and service management.

### Revisit Conditions

Reconsider hosting responsibilities if Android background restrictions, network limitations, or TV browser security requirements make this approach impractical.

---

## ADR-008: Optional STUN and TURN Connectivity

**Status:** Accepted

### Context

Direct local connectivity should be sufficient for the initial same-network scenario.

Some network configurations may require additional connectivity mechanisms.

STUN and TURN are available WebRTC technologies for handling different connectivity scenarios.

### Decision

Adopt the following policy:

**STUN:**
- Optional connectivity assistance.
- May be evaluated after local-only connectivity works.
- Does not relay video traffic.

**TURN:**
- Optional external media relay.
- Not enabled by default.
- Requires explicit user authorization.
- Must clearly disclose when video leaves the local network.

Direct local communication remains the preferred connection method.

### Consequences

The architecture must distinguish direct media transmission from externally relayed media.

The application should provide connection information sufficient to identify whether an external relay is being used.

TURN should not be introduced without a demonstrated technical requirement.

### Revisit Conditions

Reconsider TURN integration if testing identifies network scenarios where direct connectivity cannot be established and the user requires fallback connectivity.

---

## ADR-009: Initial Target Platforms and Devices

**Status:** Accepted

### Context

The initial implementation is intended to solve a specific screen-mirroring problem involving existing devices.

Expanding device compatibility too early would increase testing and implementation complexity.

### Decision

Use the following devices as the initial validation targets:

| Role | Device |
|---|---|
| Sender | Samsung Galaxy A06 |
| Sender | Samsung Galaxy A07 |
| Receiver | Samsung T5300 40-inch Smart TV |

Initial development will focus on Android senders and the Samsung TV browser.

Support for additional Android devices and receiver platforms may be introduced later.

### Consequences

Compatibility testing must use the actual target hardware.

Device model, Android version, TV firmware, and browser capabilities should be recorded during validation.

Passing a test on one device does not automatically establish compatibility with another.

### Revisit Conditions

Expand the target device matrix after achieving a working end-to-end implementation.

---

## ADR-010: No Cloud Dependency for Primary Casting

**Status:** Accepted

### Context

The project prioritizes user privacy, local communication, and independence from external infrastructure.

Although internet-assisted connectivity may be useful, the application should not depend on cloud infrastructure for ordinary casting.

### Decision

The primary casting workflow must not require:

- Cloud-hosted application backends.
- User accounts.
- Cloud-based media processing.
- External signaling services.
- Mandatory external TURN relays.

The local Android application should provide the services needed for the initial same-network casting experience.

Optional internet services may be introduced only where justified by technical requirements and user consent.

### Consequences

The implementation must keep essential casting functionality operational without internet access.

External connectivity services must remain optional and must not silently introduce external media transmission.

### Revisit Conditions

Reconsider only if a future requirement genuinely cannot be supported by the local-first architecture.

---

## ADR-011: Privacy-First Screen Sharing

**Status:** Accepted

### Context

LanMirror transmits Android screen content to a television.

A device screen may contain sensitive information, including banking applications, passwords, payment information, authentication screens, and personal messages.

Screen mirroring must therefore prioritize user privacy and explicit control rather than automatically sharing everything displayed on the device.

Android also provides protected-content mechanisms, including `FLAG_SECURE`, that applications must respect.

### Decision

Discard pending or queued screen frames when sharing is paused. Frames captured before or during a pause must not be transmitted after sharing resumes.

Adopt privacy-first screen sharing as a mandatory requirement for the initial release.

The application must:

- Require explicit user authorization before screen capture.
- Display a privacy reminder before sharing begins.
- Clearly indicate when screen sharing is active.
- Provide accessible Pause Sharing and Stop Sharing controls.
- Require explicit user action to resume after an intentional pause.
- Respect Android secure-window and protected-content restrictions.
- Never bypass `FLAG_SECURE` or equivalent platform protections.
- Never record or persist screen content.
- Process screen content in memory.
- Stop capture when the session ends or permission is revoked.
- Never silently restart screen capture after interruption.
- Require user confirmation before reconnecting and resuming screen sharing.

LanMirror cannot reliably identify every sensitive application or screen. The application must not promise universal automatic detection or protection of sensitive applications.

### Consequences

Privacy controls become part of the initial application design rather than optional future enhancements.

The implementation must account for:

- Screen-capture permission lifecycle.
- Pause and resume behavior.
- Capture termination and resource cleanup.
- Secure-window restrictions.
- Interrupted sessions and reconnection behavior.
- User awareness of sensitive screen content.

Security and privacy testing must cover these scenarios.

### Revisit Conditions

Reconsider implementation details only if Android platform requirements or practical testing identify necessary changes.

The fundamental requirements to respect platform security protections and maintain user control over screen sharing must remain in place.

---

## ADR-012: Personal Signed APK Distribution

**Status:** Accepted

### Context

LanMirror is initially a personal project intended to run on the user's Android devices.

Publishing the application to Google Play or another application store is not required.

The application should be installable through a personally distributed Android APK while respecting Android and Samsung security controls.

### Decision

Use a personally signed Android APK for initial application distribution.

The distribution approach must:

- Sign release APKs using an appropriate signing key.
- Keep signing keys and private credentials outside the public repository.
- Document the installation process.
- Respect Android's installation-from-unknown-sources permission requirements.
- Document relevant Samsung Auto Blocker restrictions.
- Avoid requiring USB debugging or USB tethering for normal application operation.
- Avoid requiring Auto Blocker to remain disabled during normal application operation.

APK signing provides application integrity and supports consistent application updates. It does not bypass Samsung Auto Blocker or automatically make an APK trusted by the device.

If Samsung security settings prevent installation, the user must remain in control of any temporary security-setting changes.

### Consequences

The project does not require application-store publishing or commercial distribution infrastructure.

Development and release workflows must account for:

- Release APK signing.
- Secure signing-key storage.
- APK installation permissions.
- Samsung Auto Blocker behavior.
- Installation testing on the target Samsung devices.
- Updating an existing installation with a compatible signing key.

Normal casting functionality must not depend on ADB, USB debugging, USB tethering, or a permanent connection to a development computer.

### Revisit Conditions

Reconsider the distribution approach if the project later requires a different distribution channel or broader release process.

---

## 4. Adding Future Decisions

New architectural decisions should be added using the following template:

```markdown
## ADR-XXX: Decision Title

**Status:** Proposed / Accepted / Deprecated / Superseded

### Context

Describe the problem or requirement.

### Decision

Describe the selected approach.

### Consequences

Explain technical benefits, trade-offs, and implementation implications.

### Revisit Conditions

Explain when the decision should be reconsidered.
```

Decision IDs should remain sequential and must not be reused.

When a decision is replaced, retain the original record and update its status to Superseded or Deprecated. Reference the newer ADR.

---

## 5. Related Documentation

- [Project README](../README.md)
- [Architecture](ARCHITECTURE.md)
- [Development Roadmap](ROADMAP.md)
- [Testing Strategy](TESTING.md)
- [Security Guidelines](SECURITY.md)
- [Third-Party Dependencies](THIRD_PARTY.md)
- [Contribution Guidelines](../CONTRIBUTING.md)

---

**Document Status:** Initial Decision Register — Established During Repository Initialization.
