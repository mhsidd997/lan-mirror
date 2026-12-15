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
- Support future Android devices and additional receiver platforms.

## 3. Core Architecture Principles

### 3.1 Local Network First, Internet Optional

LanMirror should prioritize direct communication between the Android sender and TV receiver over the local network.

Internet connectivity may be used for optional connection establishment or fallback connectivity when necessary.

The application must not require internet connectivity for its primary same-network casting functionality.

### 3.2 Direct Media Transmission

The preferred media path is a direct WebRTC connection between the sender and receiver.

External media relay services should not be used when a direct connection is available.

### 3.3 Privacy and User Control

Screen sharing must require explicit user authorization.

Users should be informed when screen content would be transmitted outside their local network.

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
- Manage connection state.
- Host the local receiver webpage.
- Host the local signaling endpoint.
- Coordinate screen capture and streaming components.
- Display connection errors and status information.
- Indicate when external network services or media relaying are being used.

The application should keep UI logic separate from Android-specific operations.

### 5.2 Screen Capture

**Technology:** Android MediaProjection API

MediaProjection provides Android's screen-capture functionality.

Responsibilities:

- Request user authorization.
- Capture the display.
- Manage capture lifecycle.
- Handle capture termination.
- Provide video frames to the streaming pipeline.

Screen capture must remain subject to Android platform permissions and security restrictions.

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

## 7. Casting Lifecycle

The expected casting lifecycle is:

1. User opens LanMirror.
2. Application initializes its local communication services.
3. Application displays the local receiver address.
4. User opens the address in the TV browser.
5. TV receiver establishes the signaling connection.
6. User initiates casting on the Android device.
7. Android requests screen-capture permission.
8. User approves the screen-capture request.
9. Screen capture and video encoding begin.
10. WebRTC evaluates available connectivity candidates.
11. A suitable direct media connection is established.
12. TV displays the incoming screen stream.
13. User stops casting.
14. Media capture and streaming services are stopped.
15. The application releases session resources.

The implementation must handle unexpected disconnections and user-initiated cancellation.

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

The implementation should:

- Require explicit user authorization before screen capture.
- Provide a clear way to stop an active casting session.
- Prioritize keeping screen content within the local network.
- Avoid mandatory cloud-based media storage or transmission.
- Prevent unauthorized devices from joining a casting session.
- Validate signaling messages.
- Restrict receiver sessions to authorized participants.
- Release media and network resources when sessions end.
- Clearly identify when external network services are used.
- Clearly disclose when video would leave the local network.
- Require explicit authorization before using an external TURN relay.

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

Optional TURN integration may be considered later if testing identifies a genuine connectivity requirement.

## 13. Target Device Compatibility

The initial compatibility targets are:

| Role | Device | Status |
|---|---|---|
| Sender | Samsung Galaxy A06 | Pending validation |
| Sender | Samsung Galaxy A07 | Pending validation |
| Receiver | Samsung T5300 40-inch Smart TV | Pending validation |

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

These enhancements must not introduce unnecessary complexity into the initial implementation.

## 16. Related Documentation

- [Project README](../README.md)
- [Development Roadmap](ROADMAP.md)
- [Technical Decisions](DECISIONS.md)
- [Testing Strategy](TESTING.md)
- [Security Guidelines](SECURITY.md)
- [Third-Party Dependencies](THIRD_PARTY.md)
- [Contribution Guidelines](../CONTRIBUTING.md)

---

**Document Status:** Proposed Architecture — Pending Feasibility Validation.