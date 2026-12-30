# LanMirror — Architecture

## 1. Purpose

This document describes the proposed system architecture, major components, communication flow, technology choices, and technical constraints for LanMirror.

The architecture is intended to support Android screen mirroring to compatible television browsers, prioritizing direct local-network communication while allowing optional internet-assisted connectivity where technically beneficial.

**Architecture Status:** Proposed — Pending Technical Feasibility Validation

## 2. Architecture Goals

The architecture should satisfy the following goals:

- Capture an Android device's screen with explicit user permission.
- Stream screen content directly over a local network whenever possible.
- Display the incoming stream on a compatible receiver.
- Operate without requiring an internet connection for ordinary local-network casting.
- Allow optional internet-assisted connection establishment when needed.
- Avoid mandatory cloud infrastructure and external video relay services.
- Minimize dependencies and unnecessary background services.
- Separate application logic from platform-specific functionality.
- Maintain clear component responsibilities.
- Support the initial Samsung Galaxy A06/A07 sender devices and Samsung T5300 receiver.

## 3. Core Architecture Principles

### 3.1 Local Network First, Internet Optional

LanMirror should prioritize direct communication between the Android sender and TV receiver over the local network.

Internet connectivity may be used for optional connection establishment or fallback connectivity when necessary.

The application must not require internet connectivity for its primary same-network casting functionality.

### 3.2 Direct Media Transmission

The preferred media path is a direct WebRTC connection between the sender and receiver.

External media relay services should not be used when a direct connection is available.

### 3.3 Privacy-First Screen Sharing

Screen sharing must require explicit user authorization.

The user must remain in control of screen capture throughout the session.

The application must:

- Display a privacy reminder before screen sharing starts.
- Clearly indicate when screen sharing is active.
- Provide accessible Pause Sharing and Stop Sharing controls.
- Allow users to pause sharing before opening sensitive applications.
- Respect Android secure-window and protected-content restrictions.
- Never bypass `FLAG_SECURE` or similar platform protections.
- Avoid recording or persisting screen content.
- Stop capture when a session ends or permission is revoked.
- Never silently restart screen capture after interruption.

LanMirror cannot reliably identify every sensitive application or screen. Privacy controls must therefore combine Android platform protections with clear user controls and reminders.

### 3.4 Lightweight Implementation

The architecture should avoid unnecessary services, dependencies, and infrastructure.

## 4. System Overview

LanMirror consists of three primary components:

1. **Android Sender:** Captures the screen, manages the casting session, and transmits media.
2. **Local Communication Layer:** Hosts the receiver interface and coordinates the connection between devices.
3. **TV Receiver:** Runs in a compatible television browser and displays the incoming media stream.

### High-Level Architecture

```mermaid
flowchart TB
    subgraph Android["Android Device — Sender"]
        UI[".NET MAUI Application"]
        Capture["Android MediaProjection"]
        Encoder["Video Encoding"]
        RTC["WebRTC Engine"]
        LocalHost["Local HTTP / WebSocket Host"]

        UI --> Capture
        Capture --> Encoder
        Encoder --> RTC
        UI --> LocalHost
    end

    subgraph Network["Local Network"]
        Signaling["Local Signaling Connection"]
        Media["Direct WebRTC Media Connection"]
    end

    subgraph TV["TV Receiver"]
        Browser["TV Web Browser"]
        ReceiverUI["HTML / CSS / JavaScript Receiver"]
        Video["Video Playback"]

        Browser --> ReceiverUI
        ReceiverUI --> Video
    end

    LocalHost <--> Signaling
    Signaling <--> ReceiverUI
    RTC <--> Media
    Media <--> ReceiverUI

    Internet["Optional Internet Services"]

    RTC -. "Optional STUN / TURN" .-> Internet
```

The diagram represents the proposed logical architecture. Optional external connectivity services are not required for the initial same-LAN implementation.

## 5. Component Architecture

### 5.1 Android Application

**Technology:** C# / .NET MAUI

The Android application is responsible for managing the user experience and overall casting lifecycle.

Responsibilities:

- Start and stop casting sessions.
- Request screen-capture permission.
- Display a privacy reminder before sharing.
- Manage connection state.
- Provide Pause Sharing, Resume Sharing, and Stop Sharing controls.
- Host the local receiver webpage.
- Host the local signaling endpoint.
- Coordinate screen capture and streaming components.
- Display connection errors and status information.
- Indicate when external network services or media relaying are being used.
- Require user confirmation before reconnecting after an interrupted session.

The application should keep UI logic separate from Android-specific operations.

### 5.2 Screen Capture

**Technology:** Android MediaProjection API

MediaProjection provides Android's screen-capture functionality.

Responsibilities:

- Request user authorization.
- Capture the display.
- Manage capture lifecycle.
- Handle capture termination.
- Respect Android secure-window and protected-content restrictions.
- Provide video frames to the streaming pipeline when permitted.
- Support pausing and stopping capture.

Screen capture must remain subject to Android platform permissions and security restrictions.

The application must not attempt to bypass `FLAG_SECURE` or other protected-content restrictions.

LanMirror cannot guarantee automatic detection of all sensitive applications. Users must be able to pause sharing before interacting with sensitive content.

### 5.3 Video Encoding

**Proposed technology:** Android MediaCodec / hardware-accelerated video encoding.

Responsibilities:

- Encode captured screen frames.
- Reduce network bandwidth requirements.
- Provide video in a format supported by the streaming pipeline.
- Support adaptive resolution and bitrate where practical.

H.264 is the initial preferred codec candidate, subject to sender and receiver compatibility testing.

The exact encoder integration may be handled by the selected WebRTC implementation.

### 5.4 Streaming Engine

**Technology:** WebRTC

WebRTC is responsible for real-time media transmission.

Responsibilities:

- Establish peer-to-peer connectivity.
- Transport video and, in a later phase, audio.
- Exchange connection information through the signaling layer.
- Handle connection state and media delivery.
- Support encryption and media transport security.
- Evaluate available network paths and select a suitable connection.

The preferred implementation is a native WebRTC engine integrated with the Android application through suitable .NET bindings or platform integration.

### 5.5 Local Communication Host

**Proposed technology:** Lightweight local HTTP and WebSocket services.

The Android application will host two local services.

**HTTP receiver host:**

- Serves the receiver webpage.
- Provides the receiver's static assets.
- Allows the TV browser to load the interface.

**WebSocket signaling host:**

- Exchanges WebRTC offers and answers.
- Exchanges ICE candidates.
- Coordinates the casting session.
- Reports connection status.

These services will run locally on the Android device.

The implementation technology and required browser security configuration remain subject to validation.

### 5.6 TV Receiver

**Technology:** HTML, CSS, JavaScript and browser WebRTC APIs.

The initial receiver will be a browser-based interface.

Responsibilities:

- Load the receiver webpage.
- Establish a connection with the Android signaling endpoint.
- Negotiate a WebRTC session.
- Receive the media stream.
- Render video using the browser's video playback capabilities.
- Display connection and playback status.

A dedicated Samsung Tizen application is not part of the initial implementation scope.

## 6. Communication Architecture

### 6.1 Local Network Connectivity

The initial implementation assumes that the Android device and television can communicate over the same accessible local network.

The router provides local network connectivity.

Internet connectivity is not required for the intended same-network casting workflow.

Network conditions that may affect connectivity include:

- Wireless client isolation.
- Guest network restrictions.
- Device-to-device firewall restrictions.
- Different network segments or VLANs.
- Unavailable local network interfaces.

### 6.2 Receiver Access

The Android application will expose a local receiver address.

Example:

```text
http://192.168.1.25:8080
```

The address and port are illustrative and will be determined dynamically.

The user can open this address using the television's web browser.

Automatic receiver discovery may be considered after the initial proof of concept. Manual connection is acceptable for the first implementation.

### 6.3 Signaling

WebSocket will be evaluated for local signaling.

The proposed negotiation flow is:

1. The TV browser opens the receiver interface.
2. The receiver establishes a signaling connection with the Android application.
3. The receiver and Android application exchange WebRTC session descriptions.
4. ICE candidates are exchanged.
5. WebRTC evaluates available network paths.
6. The peer-to-peer media connection is established when possible.

Local signaling is the default for the initial architecture.

An external signaling service is not required for the initial same-network implementation.

### 6.4 Media Transport

WebRTC will carry the media stream between the Android sender and television receiver.

The preferred connection strategy is:

1. Attempt direct local-network connectivity.
2. Prioritize local network candidates.
3. Use optional internet-assisted STUN connectivity when appropriate.
4. Consider TURN relay only when direct connectivity is unavailable and the user has authorized external media relay.

The initial implementation should not configure mandatory external ICE services.

When direct local connectivity is available, video should remain within the local network.

### 6.5 Internet-Assisted Connectivity

Internet services may be introduced as optional enhancements.

**STUN:**

- Helps discover network connectivity information.
- Can provide additional ICE candidates.
- Does not relay the video stream.

**ICE:**

- Evaluates available connection candidates.
- Selects a usable communication path.
- Supports direct local and other connectivity options.

**TURN:**

- Relays media when a direct connection cannot be established.
- Requires an external relay service.
- Causes screen content to travel outside the local network.

TURN should remain optional and disabled by default.

Using an external TURN relay must be clearly communicated to the user and require explicit authorization.

Internet-assisted connectivity is intended to improve connection availability, not to guarantee better streaming performance.

External relaying may introduce additional latency and bandwidth usage.

Remote casting across unrelated networks is not part of the initial project scope.

## 7. Casting Lifecycle and Privacy Controls

The expected casting lifecycle is:

1. User opens LanMirror.
2. Application initializes its local communication services.
3. Application displays the local receiver address.
4. User opens the address in the TV browser.
5. TV receiver establishes the signaling connection.
6. User initiates casting on the Android device.
7. Application displays a privacy reminder.
8. User confirms that they intend to share the screen.
9. Android requests screen-capture permission when required.
10. User approves the screen-capture request.
11. Screen capture and video encoding begin.
12. Application displays a clear active-sharing indication.
13. WebRTC evaluates available connectivity candidates.
14. A suitable direct media connection is established.
15. TV displays the incoming screen stream.
16. User may pause sharing at any time.
17. While paused, screen content must not be transmitted.
18. User may explicitly resume sharing.
19. User stops casting when finished.
20. Media capture and streaming services are stopped.
21. The application releases session resources.

### 7.1 Pause and Resume

Pause Sharing must stop screen-content transmission.

The application must provide a clear paused state.

Resuming requires an explicit user action.

The implementation must not automatically resume sharing after an intentional pause.

Frames queued before or during a pause must not be transmitted after sharing resumes. Any pending frames must be discarded before transmission resumes.

### 7.2 Stop and Session Termination

When the user stops sharing:

- Screen capture must terminate.
- Media transmission must stop.
- Capture and encoding resources must be released.
- Temporary session credentials must be invalidated when the session ends.
- Unnecessary network services must be closed.

### 7.3 Permission Revocation and Session Interruption

The implementation must handle Android permission revocation, unexpected capture termination, and network interruptions.

If screen capture permission is revoked or the capture session terminates:

- Stop screen capture.
- Stop media transmission.
- Release associated resources.
- Display an appropriate status message.
- Do not silently restart capture.

If the connection is interrupted:

- Do not silently resume screen sharing.
- Require user confirmation before reconnecting and resuming.
- Request Android screen-capture permission again when required by the platform.

Automatic connection recovery may be considered, but it must never silently restart screen capture.

## 8. Technology Stack

| Layer | Technology |
|---|---|
| Primary language | C# |
| Application framework | .NET MAUI |
| Initial platform | Android |
| Screen capture | Android MediaProjection |
| Video encoding | Android MediaCodec / WebRTC integration |
| Streaming | Native WebRTC engine |
| Signaling | WebSocket |
| Local receiver hosting | Embedded HTTP service |
| Receiver interface | HTML, CSS, JavaScript |
| Receiver platform | Compatible TV browser |
| Primary connectivity | Local Wi-Fi |
| Optional connectivity assistance | STUN / ICE |
| Optional media relay | TURN |

The stack represents the current proposed direction. Dependency and implementation choices will be recorded in the technical decision log.

## 9. Security and Privacy

Security and privacy are fundamental architecture requirements.

The implementation must:

- Require explicit user authorization before screen capture.
- Display a privacy reminder before sharing.
- Provide a visible active-sharing indication.
- Provide accessible Pause Sharing and Stop Sharing controls.
- Respect Android secure-window and protected-content restrictions.
- Never bypass `FLAG_SECURE`.
- Avoid recording or persisting screen content.
- Prioritize keeping screen content within the local network.
- Prevent unauthorized devices from joining a casting session.
- Validate signaling messages.
- Restrict receiver sessions to authorized participants.
- Release media and network resources when sessions end.
- Clearly identify when external network services are used.
- Clearly disclose when video would leave the local network.
- Require explicit authorization before using an external TURN relay.

LanMirror cannot reliably detect every sensitive application or screen. Users must be able to pause sharing before interacting with sensitive content.

WebRTC media transport security and the receiver's browser security requirements must be verified during implementation.

See [SECURITY.md](SECURITY.md) for additional security requirements.

## 10. Error Handling and Reliability

The application should account for:

- Screen-capture permission denial.
- Screen capture being revoked.
- Receiver webpage unavailable.
- Signaling connection failure.
- WebRTC connection failure.
- Video codec incompatibility.
- Network disconnection.
- Unsupported browser capabilities.
- Unexpected application termination.
- Optional external connectivity services being unavailable.

The application should provide meaningful status messages and clean up resources when a session ends.

Automatic reconnection and alternative connectivity paths may be introduced after the initial proof of concept.

Automatic recovery must not silently restart screen capture or resume sharing without user confirmation.

## 11. Initial Performance Targets

The following are provisional development targets, not measured performance guarantees.

| Attribute | Initial Target |
|---|---|
| Video resolution | 720p |
| Frame rate | 30 FPS |
| Higher resolution | 1080p, subject to validation |
| Primary connectivity | Direct local network |
| Internet requirement | None for ordinary same-LAN casting |
| External streaming services | None required |
| Audio | Future enhancement |

Performance will depend on hardware encoding, TV browser decoding, Wi-Fi conditions, selected connectivity path, and available network bandwidth.

Direct local media transmission is preferred to minimize additional network hops and avoid unnecessary relay latency.

## 12. Initial Scope and Non-Goals

### In Scope

- Android screen capture.
- Local-network communication.
- WebRTC video streaming.
- Browser-based TV receiver.
- Basic device connection and disconnection.
- Local signaling.
- Direct local media transport.
- Privacy-first screen-sharing controls.
- Respect for Android secure-window restrictions.
- Feasibility evaluation of optional STUN connectivity.

### Out of Scope

- Mandatory cloud streaming infrastructure.
- User accounts and subscription functionality.
- Public receiver hosting.
- Dedicated iOS application.
- Dedicated Samsung Tizen application.
- Remote casting as an initial feature.
- Mandatory external TURN relay.
- Circumvention of protected-content restrictions.
- Screen recording or persistent screen storage.
- Commercial distribution requirements.

Optional TURN integration may be considered later if testing identifies a genuine connectivity requirement.

## 13. Target Device Compatibility and Environment Validation

The initial compatibility targets are:

| Role | Device | Environment / Preliminary Validation | LanMirror Compatibility |
|---|---|---|---|
| Sender | Samsung Galaxy A06 | MAUI build, installation, and launch passed | Pending |
| Sender | Samsung Galaxy A07 | MAUI build, installation, and launch passed | Pending |
| Receiver | Samsung T5300 40-inch Smart TV | Windows Miracast connection confirmed | Pending |

Additional observation:

| Device | Observation | LanMirror Compatibility |
|---|---|---|
| Xiaomi Redmi 12C | Native casting to Samsung T5300 observed by user | Not tested; outside initial implementation scope |

The A06 and A07 validation used a temporary MAUI environment-check application. It confirms that the development toolchain can build, install, and launch a MAUI application on those devices.

It does not confirm that LanMirror screen capture, video streaming, or TV receiver functionality works.

The Windows Miracast test confirms that the TV can receive a Windows wireless-display connection. It does not establish compatibility with LanMirror's proposed Android/WebRTC architecture.

Compatibility must be established through practical testing rather than assumptions based on device specifications.

## 14. Technical Risks and Feasibility Questions

The following items must be validated before committing to the complete architecture:

1. Does the Samsung T5300 browser expose the required WebRTC APIs?
2. Can the TV browser decode and render the selected video codec?
3. Can the TV browser access a receiver webpage hosted by the Android application?
4. Do browser security restrictions require HTTPS for the proposed receiver implementation?
5. Can the Android application integrate MediaProjection with the selected WebRTC engine?
6. Can the application host its HTTP and WebSocket services while maintaining an active screen-capture session?
7. Can both devices establish a direct connection under typical home Wi-Fi conditions?
8. What latency and image quality can be achieved on the target devices?
9. Can the Android application distinguish local connectivity from external relay usage?
10. What additional scenarios would genuinely benefit from optional STUN or TURN services?
11. How do secure-window restrictions behave on the target Android devices?
12. Can Pause Sharing reliably stop media transmission and release or suspend the necessary capture resources?
13. Can the release APK be installed on the target Samsung devices under their security settings?
14. How will receiver pairing and session authorization prevent unauthorized devices on the local network from joining a casting session?

Unresolved questions will be tracked through technical feasibility issues.

## 15. Future Considerations

The following enhancements may be considered after the initial working implementation:

- Automatic receiver discovery.
- QR-code pairing.
- Temporary PIN-based pairing.
- Audio streaming.
- Adaptive resolution and bitrate.
- Full-screen receiver controls.
- Improved connection recovery.
- Additional Android device compatibility.
- Optional STUN integration.
- User-authorized TURN fallback.
- Support for other compatible receiver platforms.

These enhancements must not introduce unnecessary complexity into the initial implementation or weaken the privacy requirements.

## 16. Related Documentation

- [Project README](../README.md)
- [Development Roadmap](ROADMAP.md)
- [Technical Decisions](DECISIONS.md)
- [Testing Strategy](TESTING.md)
- [Security Guidelines](SECURITY.md)
- [Development Setup](DEVELOPMENT_SETUP.md)
- [Third-Party Dependencies](THIRD_PARTY.md)
- [Contribution Guidelines](../CONTRIBUTING.md)

---

**Document Status:** Proposed Architecture — Pending Feasibility Validation.
