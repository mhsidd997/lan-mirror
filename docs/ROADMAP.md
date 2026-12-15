# LanMirror — Development Roadmap

## 1. Purpose

This document outlines the planned development phases, milestones, priorities, and completion criteria for LanMirror.

The roadmap provides a structured development direction while allowing technical decisions to evolve based on feasibility testing and implementation results.

**Project Status:** In Development — Repository Initialization

## 2. Project Vision

Build a lightweight Android screen-mirroring application that streams a mobile device's screen to a compatible television or display.

The project prioritizes:

- Direct local-network communication.
- Internet-independent casting for devices on the same accessible network.
- Optional internet-assisted connectivity when technically beneficial.
- User privacy and control.
- Reliable screen capture and video transmission.
- Minimal infrastructure and dependencies.
- Maintainable C#/.NET implementation.

## 3. Initial Target Devices

| Role | Device | Status |
|---|---|---|
| Sender | Samsung Galaxy A06 | Pending validation |
| Sender | Samsung Galaxy A07 | Pending validation |
| Receiver | Samsung T5300 40-inch Smart TV | Pending validation |

Initial development will focus on these devices before expanding compatibility.

## 4. Development Principles

### 4.1 Feasibility Before Implementation

Validate important platform and technology assumptions before committing to full implementation.

### 4.2 Incremental Development

Build and test small functional components before integrating them into the complete application.

### 4.3 Local Network First

Prioritize direct local-network connections while retaining the option of internet-assisted connectivity.

### 4.4 Documented Decisions

Record significant architecture and technology changes in `DECISIONS.md`.

### 4.5 Quality Before Expansion

Prioritize a reliable end-to-end casting experience before adding secondary features or supporting additional platforms.

## 5. Development Phases

### Phase 0 — Repository and Documentation Initialization

**Status:** In Progress

**Objective:** Establish a professional repository structure and development workflow.

Scope:

- Initialize the GitHub repository.
- Establish `main` and `develop` branches.
- Define feature-branch and pull-request workflows.
- Create the documentation baseline.
- Establish coding conventions.
- Document the initial architecture and technical decisions.

Deliverables:

- Repository structure.
- README.
- Architecture documentation.
- Development roadmap.
- Architecture decision records.
- Testing guidelines.
- Security guidelines.
- Third-party dependency documentation.
- Contribution guidelines.
- Initial changelog.

Completion Criteria:

- Repository structure is approved.
- Required documentation is reviewed.
- Development workflow is established.
- LMR-001 is merged into `develop`.

### Phase 1 — Development Environment and Technical Feasibility

**Status:** Planned

**Objective:** Verify that the proposed technologies can work together on the target hardware.

#### 1.1 Development Environment

- Verify installed .NET SDK and .NET MAUI workloads.
- Verify Android SDK and required build tools.
- Confirm Android device debugging.
- Validate the development environment using a minimal application.

#### 1.2 Samsung TV Browser Feasibility

- Inspect the Samsung T5300 TV firmware and browser version.
- Verify browser JavaScript capabilities.
- Check WebRTC API availability.
- Test supported video codecs.
- Investigate local HTTP and WebSocket connectivity.
- Investigate browser security requirements for WebRTC.
- Verify full-screen video playback behavior.

#### 1.3 Android Screen Capture Feasibility

- Validate MediaProjection integration.
- Request and obtain screen-capture permission.
- Capture the Android display.
- Verify frame delivery.
- Evaluate MediaCodec integration.
- Test capture lifecycle and permission revocation.

#### 1.4 Local Network Feasibility

- Verify that the phone and TV can communicate over the same network.
- Test direct local HTTP access.
- Test WebSocket connectivity.
- Investigate local firewall and wireless isolation restrictions.
- Verify that the primary connection works without internet access.

Deliverables:

- Development environment validation.
- TV browser feasibility results.
- Android screen-capture proof of concept.
- Local network connectivity test results.
- Identified technical limitations.
- Updated architecture decisions where necessary.

Completion Criteria:

- The target TV browser can run the required receiver technology, or an alternative receiver approach is documented.
- Android screen capture is demonstrated on a target device.
- Local communication between the devices is demonstrated.
- Critical technical blockers are understood and documented.

### Phase 2 — Core Streaming Proof of Concept

**Status:** Planned

**Objective:** Establish a basic end-to-end video connection between an Android device and the TV browser.

Scope:

- Select and integrate the WebRTC implementation.
- Connect Android screen capture to the media pipeline.
- Configure initial video encoding.
- Implement WebRTC signaling.
- Establish a direct local-network media connection.
- Receive and display the stream in the TV browser.

Deliverables:

- Android screen-capture component.
- Initial WebRTC integration.
- Local signaling mechanism.
- Browser-based receiver prototype.
- Working end-to-end video streaming proof of concept.

Completion Criteria:

- An Android device can capture its screen.
- The TV browser can receive the video.
- The connection works over the local network.
- The basic casting session can be started and stopped.
- No external media relay is required for the demonstrated same-network connection.

### Phase 3 — Initial Working Application

**Status:** Planned

**Objective:** Convert the technical proof of concept into a usable personal application.

Scope:

#### Android Application

- Establish application structure.
- Implement the main user interface.
- Manage casting session lifecycle.
- Integrate screen capture and streaming components.
- Host the receiver webpage locally.
- Host the signaling service locally.
- Display the receiver address.
- Display connection status.
- Provide Start and Stop Casting controls.

#### TV Receiver

- Implement the receiver interface.
- Establish signaling connections.
- Display incoming video.
- Handle connection and playback failures.
- Provide basic playback status.
- Support full-screen display.

#### Session Management

- Start and stop casting.
- Handle permission denial.
- Handle receiver disconnection.
- Clean up media and network resources.
- Handle unexpected session termination.

Deliverables:

- Functional Android application.
- Functional browser-based receiver.
- Integrated local-network casting.
- Basic error handling.
- Initial user documentation.

Completion Criteria:

- A target Android device can connect to the target TV.
- Screen mirroring works end to end.
- Users can start and stop casting.
- Screen-capture permission is handled correctly.
- The application cleans up resources after a session.
- Casting works without requiring internet connectivity.

### Phase 4 — Reliability and Performance Improvements

**Status:** Planned

**Objective:** Improve streaming quality, connection reliability, and usability.

Scope:

#### Performance

- Evaluate 720p streaming.
- Target 30 FPS.
- Investigate 1080p streaming.
- Optimize video encoding.
- Evaluate hardware acceleration.
- Implement adaptive bitrate or resolution where practical.
- Measure latency and frame drops.

#### Reliability

- Improve connection recovery.
- Handle network interruptions.
- Improve signaling error handling.
- Handle receiver browser refreshes.
- Handle application lifecycle interruptions.

#### Connectivity

- Improve local device discovery.
- Evaluate mDNS or alternative discovery mechanisms.
- Introduce manual connection fallback.
- Evaluate optional STUN connectivity.
- Investigate TURN only when a demonstrated connectivity requirement exists.

#### User Experience

- Improve connection status indicators.
- Improve error messages.
- Provide clear casting controls.
- Improve receiver interface usability.

Deliverables:

- More reliable casting sessions.
- Performance measurements.
- Improved connection handling.
- Documented connectivity behavior.

Completion Criteria:

- Casting remains stable during normal usage.
- Connection failures are handled gracefully.
- Performance is measured on the target devices.
- Internet-independent operation remains functional.
- Any external connectivity usage is clearly identified.

### Phase 5 — Audio and Additional Features

**Status:** Planned

**Objective:** Extend the initial screen-mirroring functionality.

Potential features:

- Android internal audio capture, subject to platform and application restrictions.
- Audio/video synchronization.
- QR-code pairing.
- Temporary PIN-based pairing.
- Automatic receiver discovery.
- Adaptive video quality.
- Improved orientation handling.
- Receiver controls and status information.

Deliverables:

- Selected additional features.
- Updated documentation.
- Compatibility and regression test results.

Completion Criteria:

- Each selected feature has appropriate acceptance criteria.
- Existing screen-mirroring functionality remains stable.
- Device and browser compatibility is verified.

## 6. Initial Milestone Overview

| Milestone | Description | Priority |
|---|---|---|
| M0 | Repository and documentation baseline | High |
| M1 | Development environment validation | High |
| M2 | Samsung TV browser feasibility | Critical |
| M3 | Android screen-capture feasibility | High |
| M4 | Local WebRTC proof of concept | Critical |
| M5 | Initial working application | High |
| M6 | Reliability and performance | Medium |
| M7 | Audio and usability enhancements | Medium |

Milestones are outcome-based and do not represent fixed release dates.

## 7. Issue and Branch Workflow

All implementation work will be tracked through GitHub Issues.

Development follows this workflow:

1. Create or select a GitHub issue.
2. Create a feature, fix, or documentation branch from `develop`.
3. Implement the scoped changes.
4. Run relevant tests.
5. Review code and documentation.
6. Submit a pull request targeting `develop`.
7. Merge after approval and successful validation.
8. Update related documentation and close the issue.

The `main` branch is reserved for stable project releases.

## 8. Testing Strategy

Testing will take place at multiple levels:

| Testing Level | Purpose |
|---|---|
| Unit Testing | Validate isolated application logic |
| Component Testing | Validate screen capture, signaling, and media components |
| Integration Testing | Verify communication between sender and receiver |
| Device Testing | Validate actual target hardware |
| Network Testing | Evaluate connectivity under different network conditions |
| Performance Testing | Measure resolution, FPS, latency, and stability |
| Regression Testing | Ensure existing functionality remains operational |

See `TESTING.md` for detailed testing requirements.

## 9. Known Risks and Dependencies

The development roadmap depends on several technical assumptions:

- Samsung T5300 browser WebRTC compatibility.
- TV browser video decoding capabilities.
- Browser security requirements for locally hosted receiver pages.
- MediaProjection integration with the selected .NET implementation.
- WebRTC integration with C# and Android APIs.
- Network accessibility between the phone and TV.
- Android lifecycle and foreground-service requirements.

These risks must be evaluated during Phase 1.

If a major assumption fails, the architecture and roadmap should be updated through documented decisions.

## 10. Project Scope Control

The initial project must remain focused on establishing reliable screen mirroring for the selected devices.

Features that do not directly contribute to the initial casting workflow should be postponed.

The priority is:

1. Prove technical feasibility.
2. Establish end-to-end video streaming.
3. Build a usable application.
4. Improve reliability and performance.
5. Expand functionality and compatibility.

## 11. Roadmap Maintenance

This roadmap is a living document.

Update it when:

- A milestone is completed.
- A significant technical blocker is discovered.
- Project priorities change.
- An architecture decision changes the development sequence.
- New scope is explicitly approved.

Completed work should be reflected in both the roadmap and changelog where appropriate.

---

## 12. Related Documentation

- [Project README](../README.md)
- [Architecture](ARCHITECTURE.md)
- [Architecture Decision Records](DECISIONS.md)
- [Testing Strategy](TESTING.md)
- [Security Guidelines](SECURITY.md)
- [Third-Party Dependencies](THIRD_PARTY.md)
- [Contribution Guidelines](../CONTRIBUTING.md)

---

**Document Status:** Initial Development Roadmap — Established During Repository Initialization.