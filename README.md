# LanMirror

**Local-network screen mirroring from Android devices to compatible displays.**

LanMirror is a personal software project exploring wireless Android screen mirroring over a local network, without requiring cloud infrastructure or an internet connection.

The project aims to provide a lightweight alternative when built-in screen-mirroring functionality is unavailable or incompatible between mobile devices and televisions.

> **Project Status: Repository Initialization — Feasibility**

This project is experimental. The proposed architecture and device compatibility are subject to validation.

## Project Overview

The initial objective is to develop an Android application that captures a mobile device's screen and streams it to a compatible receiver over the same local network.

The first validation target is:

| Device | Model |
|---|---|
| Mobile Sender | Samsung Galaxy A06 |
| Mobile Sender | Samsung Galaxy A07 |
| TV Receiver | Samsung T5300 40-inch Smart TV |

Additional Android devices and receiver platforms may be considered after the initial implementation.

## Key Objectives

- **Local Network First:** Stream directly over a local network.
- **Privacy:** No cloud-based screen streaming or external video relay.
- **Offline Capability:** Casting should not require internet connectivity.
- **Lightweight:** Minimize unnecessary dependencies and background services.
- **Compatibility:** Explore support across Android devices and compatible receivers.
- **Maintainability:** Follow clean architecture and established software engineering practices.

## Proposed Technology Stack

| Component | Technology |
|---|---|
| Primary Language | C# |
| Application Framework | .NET MAUI |
| Initial Target Platform | Android |
| Screen Capture | Android MediaProjection |
| Video Encoding | Android MediaCodec |
| Streaming | WebRTC |
| Local Communication | WebSocket |
| Receiver Interface | HTML, CSS, JavaScript |
| Receiver Platform | Compatible TV Browser |

The final technology choices will be confirmed through technical feasibility testing.

## How It Is Expected to Work

The proposed workflow consists of three main components:

1. **Android Sender:** Captures the mobile screen with explicit user permission and prepares the video stream.
2. **Local Communication:** Establishes the connection and transports the video over the local network.
3. **Receiver:** Receives and displays the video on a compatible television or display.

The initial design explores a browser-based TV receiver to avoid requiring a dedicated TV application.

## Development Roadmap

Development is planned in the following phases:

- [ ] Repository and documentation initialization.
- [ ] Development environment setup.
- [ ] TV browser and WebRTC feasibility testing.
- [ ] Android screen capture proof of concept.
- [ ] Local-network streaming implementation.
- [ ] Initial end-to-end screen mirroring.
- [ ] Connection reliability and performance improvements.
- [ ] Audio support exploration.
- [ ] Additional device compatibility testing.

See [docs/ROADMAP.md](docs/ROADMAP.md) for development milestones.

## Project Structure

```text
lan-mirror/
├── src/                  # Application source code
├── tests/                # Automated tests
├── docs/                 # Project documentation
├── README.md
├── CONTRIBUTING.md
├── CHANGELOG.md
└── .editorconfig
```

## Privacy and Security

Privacy is a core design requirement.

- Screen capture must require explicit user permission.
- Screen data should remain within the local network.
- No cloud-based video relay is planned.
- Active screen sharing should be visible and controllable by the user.
- Network communication and receiver pairing must be designed with security in mind.

See [docs/SECURITY.md](docs/SECURITY.md) for additional details.

## Limitations

The following limitations are anticipated and will be evaluated during development:

- Some Android applications prevent screen capture of protected content.
- Internal audio capture depends on Android platform and application restrictions.
- Receiver compatibility depends on browser capabilities and available video decoding support.
- Streaming performance depends on the devices and local network conditions.

## Development

This project uses GitHub Issues and Pull Requests to manage development.

The development workflow is:

1. Create or select a GitHub issue.
2. Create a feature branch from `develop`.
3. Implement the required changes.
4. Review and test the implementation.
5. Submit a pull request targeting `develop`.

See [CONTRIBUTING.md](CONTRIBUTING.md) for development guidelines.

## License

No license has been selected yet.

Until a license is added, the project should be treated as having no explicit permission for reuse, modification, or redistribution.

---

**Built as a personal engineering project focused on local networking, Android development, and wireless screen mirroring.**
