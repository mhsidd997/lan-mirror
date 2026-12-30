# LanMirror — Security and Privacy Guidelines

## 1. Purpose

This document defines the security and privacy requirements for LanMirror.

LanMirror captures screen content from Android devices and transmits it to a compatible television receiver.

Because screen content may contain sensitive personal information, security and privacy must be considered throughout application development.

The primary objectives are:

- Protect captured screen content.
- Prevent unauthorized access to casting sessions.
- Restrict local network services.
- Minimize exposure of sensitive information.
- Ensure users retain control over screen sharing.
- Avoid unnecessary external services and data transmission.
- Respect Android platform security protections.

**Document Status:** Security and Privacy Requirements — Updated During LMR-003

## 2. Security Principles

### 2.1 User Authorization

Screen capture must only begin after explicit user authorization through the Android platform.

The application must provide clear controls to start, pause, resume, and stop screen sharing.

Permission to capture the screen must not be treated as permanent authorization for future sessions.

### 2.2 Local Network First

Screen content should remain within the local network whenever possible.

External connectivity services must remain optional.

External media relaying must require explicit user authorization.

### 2.3 Minimum Exposure

The application should expose only the network services and functionality required for casting.

Unnecessary network ports, endpoints, and dependencies must be avoided.

### 2.4 Session-Based Access

Each casting session should have its own authorization mechanism.

Access credentials must not remain valid indefinitely.

### 2.5 Data Minimization

The initial release must process screen content in memory.

LanMirror must not record, persist, or upload screen content.

This is a mandatory privacy requirement for the initial release, not an optional feature.

### 2.6 Transparency and User Control

Users must be informed when screen capture is active.

The application must provide accessible Pause Sharing and Stop Sharing controls.

Users must be informed whenever screen content would be transmitted outside their local network.

### 2.7 Platform Security Compliance

LanMirror must respect Android platform security protections, including secure-window restrictions.

The application must never attempt to bypass restrictions imposed by Android or other applications.

## 3. Protected Assets

The following assets require protection:

| Asset | Security Concern |
|---|---|
| Captured screen content | May contain private information |
| Video stream | Unauthorized access or interception |
| Casting session | Unauthorized receiver connections |
| Pairing credentials | Unauthorized session access |
| Signaling messages | Session manipulation |
| Local network services | Unauthorized access |
| Application logs | Accidental exposure of sensitive information |
| Network information | Exposure of device addresses and connection details |
| Capture permissions | Unauthorized or unexpected screen capture |

## 4. Threat Model

LanMirror should account for the following potential threats.

### 4.1 Unauthorized Receiver

An unauthorized device connected to the same network attempts to join an active casting session.

**Required Protection:**

- Use session-based authorization.
- Validate receiver connection requests.
- Restrict the session to the intended receiver.
- Reject unauthorized connections.

### 4.2 Local Network Access

A device on the same Wi-Fi network attempts to access the application's local services.

**Required Protection:**

- Validate incoming HTTP and WebSocket requests.
- Restrict access to intended receiver functionality.
- Use pairing authorization.
- Avoid treating possession of a local IP address as proof of authorization.

### 4.3 Signaling Manipulation

An unauthorized device attempts to modify WebRTC signaling messages or interfere with connection establishment.

**Required Protection:**

- Validate signaling messages.
- Associate messages with the correct casting session.
- Authenticate the receiver.
- Reject unexpected or unauthorized session messages.

### 4.4 Unauthorized Media Access

An unauthorized party attempts to access transmitted screen content.

**Required Protection:**

- Use WebRTC's secure media transport.
- Avoid unencrypted media transmission.
- Validate session establishment.
- Prevent unauthorized devices from participating in an active session.

### 4.5 Accidental External Transmission

Screen content is accidentally routed through an external media relay.

**Required Protection:**

- Prioritize direct local connectivity.
- Disable external TURN relaying by default.
- Clearly identify relay usage.
- Require explicit user authorization before external media relaying.

### 4.6 Sensitive Information in Logs

Application logs may accidentally contain session tokens, signaling information, or other sensitive data.

**Required Protection:**

- Avoid logging authentication credentials.
- Never record screen content in logs.
- Minimize logging of sensitive network information.
- Redact sensitive information from diagnostic output.

### 4.7 Accidental Exposure of Sensitive Screens

The user may open a banking application, password manager, payment application, authentication screen, or another application containing sensitive information while screen sharing is active.

**Required Protection:**

- Respect Android secure-window restrictions, including `FLAG_SECURE`.
- Never bypass application-level screen-capture restrictions.
- Provide an accessible Pause Sharing control.
- Remind users to pause sharing before opening sensitive applications.
- Do not claim that LanMirror can automatically identify every sensitive application or screen.

LanMirror cannot guarantee that every sensitive application uses Android's secure-window protections. User awareness and accessible sharing controls remain necessary.

## 5. Android Screen Capture Security

**Technology:** Android MediaProjection

Screen capture must follow Android platform authorization and lifecycle requirements.

Requirements:

- Request explicit user permission before starting capture.
- Do not capture the screen silently.
- Do not silently reuse permission from an earlier session.
- Clearly indicate when casting is active.
- Provide accessible Pause Sharing and Stop Sharing actions.
- Allow users to resume sharing after an intentional pause.
- Stop capture when the user terminates the session.
- Handle permission revocation and unexpected capture termination.
- Release capture and encoding resources after the session.
- Follow the foreground-service and notification requirements applicable to the supported Android versions.

### 5.1 Secure Windows and Protected Content

The application must respect Android protected-content restrictions.

This includes secure-window protections such as `FLAG_SECURE`.

Requirements:

- Do not bypass `FLAG_SECURE`.
- Do not attempt alternative capture methods to circumvent protected-window restrictions.
- Do not attempt to capture protected content through unsupported or unauthorized mechanisms.
- Accept that protected content may appear blank or unavailable in the captured stream.
- Do not promise that all sensitive applications will automatically prevent screen capture.

The application cannot reliably determine whether every displayed screen contains sensitive information.

Users must be able to pause sharing before interacting with sensitive applications.

### 5.2 Capture Lifecycle

The capture lifecycle must follow these rules:

- Capture begins only after explicit user consent.
- An intentional pause stops screen transmission.
- Discard pending or queued screen frames when sharing is paused.
- Frames captured before or during a pause must not be transmitted after sharing resumes.
- Resuming requires an explicit user action.
- Stopping a session terminates capture and releases associated resources.
- Permission revocation terminates capture.
- An interrupted session must not silently restart capture.
- A new capture session requires the appropriate Android permission flow.

## 6. Local Network Security

### 6.1 Network Exposure

The Android application will host local HTTP and WebSocket services.

These services are required for receiver webpage delivery and signaling.

Requirements:

- Expose only the functionality required by the receiver.
- Bind services to the intended local network interface where practical.
- Avoid unnecessary listening ports.
- Validate incoming requests.
- Reject unexpected HTTP routes and methods.
- Limit connection and session resource consumption.
- Stop services when they are no longer required.
- Do not configure router port forwarding or automatic public exposure.

### 6.2 Same-Network Trust

Devices connected to the same Wi-Fi network should not automatically be considered trusted.

The application must use explicit session authorization rather than relying only on network membership.

### 6.3 Browser Security

The TV browser must communicate only with the intended LanMirror receiver endpoint.

The implementation must evaluate:

- HTTP and HTTPS requirements.
- WebSocket and secure WebSocket compatibility.
- Browser security restrictions.
- Receiver webpage integrity.
- Session authorization.
- Browser behavior when reconnecting or refreshing.

The receiver's browser security requirements must be validated against the actual Samsung T5300 firmware and browser.

The implementation must not assume that a local network address or an unencrypted HTTP connection provides confidentiality or authentication.

Any credentials exchanged through local services must be protected against unauthorized access and exposure.

## 7. Casting Session Security

### 7.1 Session Authorization

Each casting session should have a temporary authorization mechanism.

Possible approaches:

- Random session token.
- Temporary PIN.
- QR-code pairing containing session information.

The final pairing mechanism will be selected during implementation.

Security requirements:

- Generate cryptographically secure, unpredictable session credentials.
- Use sufficient credential entropy to resist guessing.
- Limit repeated pairing attempts.
- Expire temporary pairing credentials.
- Avoid exposing credentials through logs or diagnostic output.

### 7.2 Session Lifecycle

Requirements:

- Generate fresh session credentials.
- Expire unused pairing credentials.
- Invalidate credentials when the session ends.
- Reject duplicate or unauthorized receiver connections.
- Restrict simultaneous receivers unless explicitly supported.
- Prevent a previous session from being reused without authorization.

### 7.3 Connection Validation and Recovery

The application must verify that signaling messages and connection requests belong to the active session.

Unexpected session messages should be rejected.

If a casting session is interrupted:

- Stop screen capture if the active sharing session cannot be maintained safely.
- Do not silently restart screen capture.
- Require user confirmation before reconnecting and resuming screen sharing.
- Request Android screen-capture permission again when required by the platform.

## 8. WebRTC Media Security

**Technology:** WebRTC

WebRTC provides secure media transport using DTLS-SRTP.

The implementation must preserve the standard secure media transport behavior.

Requirements:

- Use encrypted WebRTC media transport.
- Do not negotiate unencrypted RTP or RTCP media.
- Use authenticated and validated signaling.
- Associate negotiated peer connections with authorized sessions.
- Avoid custom cryptographic implementations where standard WebRTC security mechanisms are available.

WebRTC transport encryption does not replace application-level receiver authorization.

Reference: [RFC 8827 — WebRTC Security Architecture](https://www.rfc-editor.org/rfc/rfc8827.html).

## 9. Internet-Assisted Connectivity Security

Internet connectivity is optional.

The primary casting workflow must not require external connectivity services.

### 9.1 STUN

STUN may be evaluated as an optional connectivity-assistance mechanism.

Security considerations:

- Use only approved STUN server configurations.
- Understand that an external STUN server can observe the public network address and connection metadata of the requesting device.
- Do not treat STUN as a media relay.
- Do not require STUN for ordinary same-network casting.

### 9.2 TURN

TURN may be considered as an optional fallback if direct connectivity is unavailable.

Security requirements:

- Disabled by default.
- Enabled only when explicitly authorized.
- Inform the user that media traffic will travel through an external relay.
- Use authenticated TURN credentials.
- Avoid permanently embedded credentials in application source code.
- Provide a way to stop relayed casting.
- Clearly identify when TURN is being used.

WebRTC media should remain encrypted during relay transport.

TURN must not be introduced merely as a performance optimization.

### 9.3 External Services

The application must not silently introduce external services for:

- Screen capture.
- Media storage.
- Video processing.
- Mandatory signaling.
- Mandatory media relaying.

Any future external service must have a documented technical purpose and appropriate user disclosure.

## 10. Data Privacy and Retention

### 10.1 Screen Content

The initial release must process screen content in memory only.

It must not:

- Record screen sessions.
- Save captured screen frames or video.
- Upload screen recordings.
- Persist captured screen content.
- Send screen content to analytics services.
- Transmit screen content to external servers by default.

These restrictions apply to the initial release.

### 10.2 Application Logs

Application logs may contain technical diagnostic information.

However, they must not expose:

- Screen contents.
- Session authentication tokens.
- Pairing credentials.
- Sensitive signaling information.
- Unnecessary personal information.

### 10.3 Configuration Data

Configuration data should be limited to what is necessary for application operation.

Temporary session information should be removed when no longer required.

## 11. APK Distribution and Installation Security

LanMirror is initially a personal project and does not require publication on Google Play or another application store.

### 11.1 APK Distribution

Requirements:

- Distribute LanMirror as a personally signed Android APK.
- Sign release APKs using an appropriate signing key.
- Protect the signing key and do not commit it to the repository.
- Document the release APK installation process.
- Verify APK integrity before installation where practical.

### 11.2 Installation Permissions

Android may require the user to authorize the application used to open the APK to install applications from that source.

The user must grant the required permission through Android settings when prompted.

Installation must remain under the user's control.

### 11.3 Samsung Auto Blocker

Samsung Auto Blocker may restrict USB commands and installation of applications from unauthorized sources.

Requirements:

- Document relevant Auto Blocker installation restrictions.
- Do not claim that APK signing bypasses Auto Blocker.
- Do not require Auto Blocker to remain disabled during normal application operation.
- If installation is blocked, explain the relevant Samsung security setting and allow the user to decide whether to change it.
- Re-enable security protections after any temporary installation-related change.

The release APK must be tested with Auto Blocker enabled and disabled where practical.

### 11.4 USB Debugging and USB Tethering

USB debugging is a development and troubleshooting mechanism, not a runtime requirement.

USB tethering is not required for ordinary casting.

Normal application installation and operation must not depend on:

- ADB.
- USB debugging.
- USB tethering.
- A permanent USB connection to a development computer.

## 12. Dependency Security

LanMirror may depend on third-party libraries for:

- WebRTC functionality.
- Networking.
- Application infrastructure.
- Other required platform integrations.

Requirements:

- Use dependencies with a clear technical purpose.
- Prefer established and maintained libraries.
- Review dependency licenses.
- Track dependencies in `THIRD_PARTY.md`.
- Avoid unnecessary packages.
- Review security advisories when updating dependencies.
- Do not commit secrets or private credentials.

Dependency changes must be reviewed before integration.

## 13. Error Handling and Resource Cleanup

Security-related errors must be handled without exposing unnecessary internal information.

The application must:

- Stop media transmission after an authorization failure.
- Reject invalid signaling requests.
- Release media resources after casting ends.
- Close unnecessary network connections.
- Invalidate temporary session credentials.
- Handle unexpected application termination.
- Avoid leaving active services unnecessarily exposed.
- Avoid silently restarting capture after a session interruption.

## 14. Security Testing Checklist

The following scenarios must be validated during development.

### Screen Capture

- [ ] Capture requires explicit Android permission.
- [ ] Permission denial prevents screen sharing.
- [ ] Active capture is clearly indicated.
- [ ] Pause Sharing stops screen transmission.
- [ ] Pending and queued frames are discarded when sharing is paused.
- [ ] Frames captured before or during a pause are not transmitted after resuming.
- [ ] Resume Sharing requires an explicit user action.
- [ ] Stop Sharing terminates capture.
- [ ] Permission revocation is handled.
- [ ] Capture resources are released.
- [ ] Secure-window restrictions are respected.
- [ ] `FLAG_SECURE` is not bypassed.
- [ ] Sensitive applications are not assumed to be automatically detectable.
- [ ] Interrupted sessions do not silently restart capture.
- [ ] Reconnection requires user confirmation.

### Network Security

- [ ] Local services expose only required endpoints.
- [ ] Invalid HTTP requests are rejected.
- [ ] Unauthorized signaling requests are rejected.
- [ ] Unexpected devices cannot join an authorized session.
- [ ] Previous session credentials cannot be reused.
- [ ] Services stop when no longer required.
- [ ] Local service credentials are not exposed through unprotected communication.

### Streaming Security

- [ ] WebRTC media transport is encrypted.
- [ ] Unauthorized peers cannot receive screen content.
- [ ] Invalid session messages are rejected.
- [ ] No unencrypted media fallback is negotiated.

### Internet Connectivity

- [ ] Direct local casting works without internet.
- [ ] STUN is not mandatory for the initial local connection.
- [ ] TURN is disabled by default.
- [ ] External media relay requires explicit authorization.
- [ ] Users can identify when external relaying is active.

### Privacy

- [ ] Screen content is not recorded.
- [ ] Screen content is not persisted.
- [ ] No screen data is uploaded to external analytics services.
- [ ] Sensitive information is excluded from application logs.
- [ ] Session credentials are not permanently retained.
- [ ] Users can pause sharing before opening sensitive applications.

### APK Installation and Operation

- [ ] Release APK is digitally signed.
- [ ] Release APK signature is verified before distribution.
- [ ] APK installation and application updates are tested using the expected signing key.
- [ ] Installation instructions are documented.
- [ ] Installation behavior with Samsung Auto Blocker enabled is tested.
- [ ] Installation behavior with Samsung Auto Blocker disabled is tested.
- [ ] Normal application operation does not require USB debugging.
- [ ] Normal application operation does not require USB tethering.

Unverified scenarios must remain marked as pending.

## 15. Security Limitations and Open Questions

The following items require practical validation:

1. Whether the Samsung T5300 browser can securely access the locally hosted receiver.
2. Whether HTTPS or another trusted browser security configuration is required.
3. How session authentication should be implemented between the phone and TV browser.
4. How temporary authorization credentials should be securely exchanged.
5. How Android local network services should be restricted.
6. How the selected WebRTC implementation exposes and verifies media encryption.
7. How external relay usage can be identified reliably.
8. How secure-window restrictions behave on the target Android devices.
9. How Samsung Auto Blocker affects installation of the release APK.

The security design may evolve as these questions are answered.

No security capability should be declared implemented until it has been verified.

## 16. Security Scope and Non-Goals

### In Scope

- Android screen-capture authorization.
- Secure-window protection compliance.
- Local network service protection.
- Casting session authorization.
- WebRTC media encryption.
- Privacy-first screen-sharing controls.
- No recording or persistence of screen content.
- Optional external connectivity disclosure.
- Secure session termination.
- Personal signed APK distribution.
- Samsung Auto Blocker installation considerations.

### Out of Scope

- Enterprise identity management.
- Multi-user account systems.
- Commercial authentication infrastructure.
- Remote access from arbitrary external networks.
- Bypassing protected-content restrictions.
- Screen recording and persistent screen storage.
- Cloud-based screen storage.
- Mandatory application-store distribution.

## 17. Security Maintenance

This document must be reviewed when:

- A new network service is introduced.
- WebRTC integration changes.
- Authentication or pairing mechanisms change.
- External connectivity services are introduced.
- Screen capture behavior changes.
- APK distribution or signing changes.
- New dependencies are added.
- A security issue is identified.

Security-related architectural changes should also be recorded in `DECISIONS.md` where appropriate.

## 18. Related Documentation

- [Project README](../README.md)
- [Architecture](ARCHITECTURE.md)
- [Architecture Decision Records](DECISIONS.md)
- [Development Roadmap](ROADMAP.md)
- [Testing Strategy](TESTING.md)
- [Development Setup](DEVELOPMENT_SETUP.md)
- [Third-Party Dependencies](THIRD_PARTY.md)
- [Contribution Guidelines](../CONTRIBUTING.md)

---

**Document Status:** Security and Privacy Requirements — Updated During LMR-003.
