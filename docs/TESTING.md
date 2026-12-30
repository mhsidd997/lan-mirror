# LanMirror — Testing Strategy

## 1. Purpose

This document defines the testing strategy, testing levels, target devices, test scenarios, and acceptance criteria for LanMirror.

Testing will verify application functionality, Android screen capture, receiver compatibility, local-network communication, media streaming, security, and performance.

The strategy prioritizes practical testing on the actual target devices.

**Document Status:** Initial Testing Strategy — Established During Repository Initialization

## 2. Testing Objectives

The testing process should verify that:

- Android screen capture works with explicit user permission.
- Captured screen content can be encoded and transmitted.
- The Samsung T5300 TV browser can establish a connection with the Android sender.
- Video is received and displayed correctly.
- Direct local-network casting works without internet connectivity.
- Casting also works when internet connectivity is available.
- Screen sharing can be started, paused, resumed, and stopped reliably.
- Application resources are released after a casting session.
- Unauthorized devices cannot join an active session.
- Streaming performance is acceptable on the target hardware.
- Both Android sender devices work independently with the same TV receiver.
- Android secure-window restrictions are respected.
- Screen content is not recorded or persisted by the application.
- Session interruptions do not silently restart screen capture.
- The personally signed release APK can be installed and used without USB debugging or USB tethering.

## 3. Testing Principles

### 3.1 Test on Actual Hardware

Testing must be performed on the actual target devices.

The initial hardware scope is strictly limited to:

- Samsung Galaxy A06.
- Samsung Galaxy A07.
- Samsung T5300 40-inch Smart TV.

Emulators and simulated environments may be used during development but cannot replace physical-device validation.

Testing must not assume compatibility with other Samsung TVs, Android TVs, Google TVs, or other Smart TV platforms.

### 3.2 Validate Incrementally

Test individual components before integrating them into the complete application.

### 3.3 Verify Offline Operation

The primary same-network casting workflow must be tested with internet connectivity disabled.

### 3.4 Separate Expected and Verified Behavior

A proposed feature or compatibility assumption must not be considered tested until its behavior has been demonstrated and recorded.

### 3.5 Document Test Results

Record test conditions, device information, expected results, actual results, and any identified issues.

## 4. Testing Levels

### 4.1 Unit Testing

**Purpose:** Verify isolated application logic.

Examples:

- Casting session state transitions.
- Connection state management.
- Configuration validation.
- Local address and port handling.
- Error handling.
- Session lifecycle logic.
- Pause, resume, and stop state transitions.
- Reconnection authorization logic.

Tests should avoid requiring physical hardware wherever practical.

### 4.2 Component Testing

**Purpose:** Verify individual application components.

Components to test:

- Screen capture integration.
- Video frame delivery.
- Video encoding integration.
- WebRTC initialization.
- WebSocket signaling.
- Local HTTP receiver hosting.
- Receiver session management.
- Screen-capture permission handling.
- Capture lifecycle and cleanup.

Native Android functionality should be tested on a physical device when simulation is insufficient.

### 4.3 Integration Testing

**Purpose:** Verify communication and functionality across multiple components.

Examples:

- Screen capture to video encoder.
- Encoded video to WebRTC.
- Android signaling service to TV receiver.
- WebRTC media reception and playback.
- Casting session termination and resource cleanup.
- Pause and resume behavior across the capture and streaming components.
- Session interruption and reconnection behavior.

### 4.4 Device Testing

**Purpose:** Verify functionality on the actual target hardware.

Initial testing devices:

| Role | Device | Platform | Status |
|---|---|---|---|
| Android Sender | Samsung Galaxy A06 | Android | Pending |
| Android Sender | Samsung Galaxy A07 | Android | Pending |
| TV Receiver | Samsung T5300 40-inch Smart TV | Samsung Tizen | Pending |

Both Android devices must be tested independently against the same TV receiver.

The following information should be recorded during testing:

- Device model.
- Android version and build.
- TV firmware version.
- TV browser version where available.
- Application version.
- Network configuration.
- Test date.

No additional sender or receiver platforms are included in the initial testing scope.

### 4.5 Network Testing

**Purpose:** Verify connection behavior under different network conditions.

Scenarios include:

- Both devices connected to the same Wi-Fi network with internet available.
- Both devices connected to the same Wi-Fi network without internet access.
- Weak Wi-Fi signal.
- Temporary network disconnection.
- Router restart.
- Wireless client isolation.
- Devices connected to separate network segments.

### 4.6 Performance Testing

**Purpose:** Evaluate streaming quality, connection reliability, and resource consumption.

Measurements should include:

- Frames per second.
- Video resolution.
- End-to-end latency.
- Frame drops.
- Connection establishment time.
- CPU usage.
- Memory consumption.
- Battery consumption.
- Device temperature.
- Network bandwidth.

Performance measurements must be recorded under known network and device conditions.

## 5. Target Testing Environment

### 5.1 Sender Devices

| Device | Primary Testing |
|---|---|
| Samsung Galaxy A06 | Screen capture, encoding, connection, streaming |
| Samsung Galaxy A07 | Screen capture, encoding, connection, streaming |

Both devices must pass the required functional and integration tests independently.

### 5.2 Receiver Device

| Device | Primary Testing |
|---|---|
| Samsung T5300 40-inch Smart TV | Receiver webpage, WebRTC, codec support, video playback |

Testing must use the TV's built-in Tizen browser.

Record the actual TV firmware and browser versions before drawing compatibility conclusions.

### 5.3 Network Environment

Testing will use the following configurations:

- Android sender connected to Wi-Fi.
- Samsung TV connected to the same accessible local network.
- Router providing local IP addresses.
- Internet connectivity available for the online test configuration.
- Internet connectivity disabled for the offline test configuration.

Both configurations must preserve local connectivity between the sender and receiver.

## 6. Functional Test Scenarios

The following scenarios form the initial functional test catalogue.

| Test ID | Scenario | Expected Result |
|---|---|---|
| TC-001 | Launch Android application | Application starts successfully |
| TC-002 | Initialize local services | Receiver host starts successfully |
| TC-003 | Display receiver address | Valid local address is displayed |
| TC-004 | Open receiver address on TV | Receiver webpage loads |
| TC-005 | Establish signaling connection | Sender and receiver establish signaling |
| TC-006 | Request screen-capture permission | Android permission prompt is displayed |
| TC-007 | Deny screen-capture permission | Casting does not start |
| TC-008 | Approve screen-capture permission | Screen capture starts |
| TC-009 | Establish WebRTC connection | Media connection is established |
| TC-010 | Display incoming video | TV displays the mobile screen |
| TC-011 | Stop casting | Media transmission stops |
| TC-012 | Reconnect after a session ends | A new session can be established following the required user authorization |
| TC-013 | Refresh receiver webpage | Recovery behavior matches the implementation design |
| TC-014 | Disconnect Wi-Fi during casting | Application detects connection loss |
| TC-015 | Resume network connectivity | Recovery or reconnection is handled appropriately without silently restarting capture |
| TC-016 | Terminate application during casting | Session resources are released |
| TC-017 | Open receiver from an unauthorized device | Unauthorized connection is rejected |
| TC-018 | Pause active screen sharing | Screen content transmission stops while the session remains paused |
| TC-019 | Resume screen sharing after user action | Capture resumes only after the user explicitly chooses to resume |
| TC-020 | Display a protected Android window using `FLAG_SECURE` | Protected content is not captured or transmitted when Android enforces the restriction |
| TC-021 | Revoke screen-capture permission during a session | Capture and media transmission stop safely |
| TC-022 | Interrupt an active casting session | Capture stops safely and the interruption is reported |
| TC-023 | Restore connectivity after session interruption | Screen capture does not restart automatically |
| TC-024 | Reconnect after session interruption | User confirmation is required before a new capture session starts |
| TC-025 | Install a personally signed release APK | Installation follows the documented Android installation and permission process |
| TC-026 | Run the installed application without USB debugging | Normal application functionality does not depend on USB debugging or USB tethering |

Test scenarios will be expanded as implementation progresses.

## 7. Local Network Testing

Local-network operation is a core project requirement.

The following scenarios must be validated independently for both Samsung Galaxy A06 and Samsung Galaxy A07, using the Samsung T5300 as the receiver.

### 7.1 Same Network — Internet Available

**Expected Result:**

- Phone and TV communicate over the same local network.
- Receiver webpage loads.
- Signaling connection succeeds.
- Video is transmitted through a direct local connection whenever possible.
- Internet connectivity does not unnecessarily introduce external media relaying.

### 7.2 Same Network — Internet Disabled

**Expected Result:**

- Phone and TV remain connected to the same local network.
- Receiver webpage loads.
- Signaling succeeds.
- WebRTC establishes a direct local connection.
- Screen mirroring continues without internet access.

This is a mandatory acceptance scenario.

**Testing note:** Internet connectivity must be disabled at the router's WAN/Internet connection while keeping its Wi-Fi network active. Turning off Wi-Fi would invalidate this test.

### 7.3 Wireless Client Isolation

**Expected Result:**

- Connection failure is detected.
- A meaningful error is displayed.
- The application does not incorrectly report a successful casting session.

### 7.4 Network Interruption

**Expected Result:**

- Application detects a broken connection.
- Media transmission stops or recovers safely.
- Session resources are not leaked.
- Screen capture does not silently restart.
- Reconnection behavior is documented.
- User confirmation is required before starting a new capture session after interruption.

Testing across unrelated network environments is limited to scenarios that help validate the initial target-device connection.

## 8. Internet-Assisted Connectivity Testing

Internet-assisted connectivity is optional and is not required for the initial implementation.

The initial testing scope focuses on establishing reliable direct connections between the two target Android phones and the Samsung T5300.

STUN and TURN integration will only be evaluated if a demonstrated technical requirement emerges.

### 8.1 STUN Testing

Deferred until local-only casting is successfully implemented.

If introduced, verify:

- STUN configuration can be enabled.
- Connectivity information is obtained when appropriate.
- Direct media connectivity is preferred when available.
- No video relay occurs merely because STUN is configured.

### 8.2 TURN Testing

Deferred until a concrete connectivity requirement exists.

When introduced, verify:

- TURN can be enabled explicitly.
- The application identifies relay usage.
- The user is informed that video leaves the local network.
- External media relay is not enabled without authorization.
- Media transmission stops correctly when a relay connection ends.

### 8.3 Offline Regression

Adding optional internet-assisted connectivity must not break same-network casting when internet access is unavailable.

## 9. Performance Testing

### 9.1 Initial Performance Targets

These are provisional development targets, not measured results.

| Attribute | Initial Target |
|---|---|
| Video resolution | 720p |
| Frame rate | 30 FPS |
| Higher resolution | 1080p, subject to validation |
| Media transport | Direct local WebRTC |
| Internet requirement | None for same-LAN casting |

### 9.2 Performance Measurements

| Metric | Measurement Purpose |
|---|---|
| Resolution | Confirm actual received video dimensions |
| FPS | Determine playback smoothness |
| End-to-end latency | Measure capture-to-display delay |
| Frame drops | Identify transmission or decoding issues |
| Bitrate | Measure media bandwidth consumption |
| CPU usage | Evaluate processing overhead |
| Memory usage | Detect excessive resource consumption |
| Battery usage | Evaluate mobile power consumption |
| Temperature | Monitor device heating during extended casting |
| Connection time | Measure time required to establish a session |

### 9.3 Performance Test Conditions

Where practical:

- Test both sender devices independently.
- Use the same router and network conditions for comparisons.
- Record signal strength or relevant network conditions.
- Run sustained casting sessions.
- Compare results at different resolutions and bitrates.
- Record whether the selected WebRTC path is direct or relayed.

Performance improvements must be based on observed measurements rather than assumptions.

## 10. Security and Privacy Testing

Security and privacy testing must verify that screen sharing only captures and transmits content with the user's explicit authorization.

Testing must cover the complete screen-capture lifecycle, secure-window restrictions, session interruption, local-network communication, and application installation.

### 10.1 Screen Capture Authorization

Verify:

- Screen capture requires explicit Android authorization.
- Permission denial prevents screen capture and casting.
- Permission revocation during an active session stops capture and transmission.
- The application does not silently request or restart screen capture after authorization is revoked.
- A new capture session requires the appropriate user authorization.

### 10.2 Protected Content and Sensitive Screens

Verify:

- Android secure-window restrictions, including `FLAG_SECURE`, are respected.
- Protected content is not captured or transmitted when Android prevents its capture.
- The application never bypasses or attempts to disable platform secure-screen protections.
- Banking, password, payment, authentication, and other sensitive applications are included in practical privacy testing where available.
- Users can pause sharing before opening sensitive applications.
- No universal automatic detection of sensitive applications or screens is assumed.

**Testing limitation:** The application cannot guarantee that every sensitive screen will be automatically detected or protected. Some applications may not use Android secure-window protections. User awareness and accessible pause and stop controls remain necessary.

### 10.3 Active Session Controls

Verify:

- Active screen sharing has a clear, visible indication.
- The user can pause screen sharing during an active session.
- Pausing stops screen-content transmission.
- Resuming requires an explicit user action.
- The user can stop screen sharing at any time.
- Stopping ends the capture session and releases associated resources.
- The application does not silently restart screen capture after stopping.

### 10.4 Session Interruption and Recovery

Verify:

- Network disconnection is detected.
- Screen capture stops safely when the casting session is interrupted.
- Restoring network connectivity does not automatically restart screen capture.
- Reconnection requires user confirmation before a new capture session starts.
- Permission revocation or application termination does not leave capture services running unexpectedly.
- Session termination releases media, network, and capture resources.

### 10.5 Screen Content Handling

Verify:

- Screen content is processed in memory for live transmission.
- Screen content is not recorded or persisted by the application.
- Temporary screen data is released when no longer required.
- Screen content is not transmitted to unauthorized external services.
- Any future external media relay is clearly disclosed and requires explicit authorization.
- TURN relay is not enabled silently.

### 10.6 Network and Receiver Security

Verify:

- Unauthorized devices cannot join an active session.
- Receiver sessions are restricted to authorized participants.
- Signaling messages are validated.
- Local services expose only their intended functionality.
- External connectivity usage is disclosed.
- Direct local-network media transmission is preferred when available.
- The application does not silently transmit screen content through an external relay.

### 10.7 Release APK Installation and Runtime

Verify:

- The release APK is signed using the project's designated signing process.
- The signing key is not committed to the public repository.
- Installation follows the documented Android unknown-source installation permission process where required.
- Installation behavior is tested with Samsung Auto Blocker enabled and disabled.
- If Android or Samsung security controls block installation, the application does not attempt to bypass those controls.
- Any required temporary security-setting changes remain under the user's control.
- Normal application operation does not require USB debugging or USB tethering.
- Normal application operation does not require Samsung Auto Blocker to remain disabled.

### 10.8 Security Test Results

Record the device, Android version, application version, test conditions, expected result, actual result, and status for each security and privacy test.

Test evidence must not expose real passwords, banking information, authentication codes, or other sensitive personal content. Use safe test screens and sanitized logs or screenshots wherever possible.

See `SECURITY.md` for the broader security requirements and design constraints.

## 11. Browser and Receiver Compatibility Testing

The only receiver in the initial project scope is the Samsung T5300 40-inch Smart TV using its built-in Tizen browser.

Testing must verify:

- Receiver webpage loading.
- JavaScript execution.
- WebSocket connectivity.
- WebRTC API availability.
- Offer and answer exchange.
- ICE candidate handling.
- Video codec support.
- Video rendering.
- Full-screen playback.
- Playback behavior after network interruption.
- Browser behavior when the page is refreshed.

The actual firmware and browser capabilities must be recorded during feasibility testing.

Compatibility with other television models, Android TV, Google TV, or other receiver platforms is not part of the initial scope.

## 12. Regression Testing

Regression testing should be performed when changes affect existing functionality.

Important regression scenarios include:

- Application startup.
- Local receiver hosting.
- Screen-capture permission.
- Video encoding.
- WebRTC connection establishment.
- Video playback.
- Stop and cleanup behavior.
- Internet-disabled casting.
- Connection recovery.
- Security and session authorization.
- Pause and resume screen sharing.
- Protected-window handling and `FLAG_SECURE` restrictions.
- Screen-capture permission revocation.
- Capture termination after session interruption.
- No automatic screen-capture restart.
- User confirmation before reconnecting.
- Screen-content non-persistence.
- Release APK installation and runtime without USB debugging.

A previously verified capability must be retested after significant changes to its dependencies or integration.

## 13. Test Result Recording

Test results should be recorded using the following format:

| Field | Description |
|---|---|
| Test ID | Unique test scenario identifier |
| Test Date | Date of execution |
| Application Version | Tested application version or commit |
| Sender Device | Actual Android device |
| Receiver Device | Samsung T5300 40-inch Smart TV |
| Network Conditions | Wi-Fi and internet configuration |
| Expected Result | Intended behavior |
| Actual Result | Observed behavior |
| Status | Pass / Fail / Blocked / Not Tested |
| Notes | Observations and defects |

Test evidence may include screenshots, logs, short recordings, and measured performance data.

Evidence must be collected using safe test content. Do not retain recordings or screenshots containing sensitive personal information. Test evidence must not be confused with application screen recording or persistence functionality.

## 14. Test Status Definitions

| Status | Meaning |
|---|---|
| Pass | Actual behavior matches expected result |
| Fail | Actual behavior does not match expected result |
| Blocked | Test cannot proceed because of an external dependency or unresolved issue |
| Not Tested | Test has not yet been executed |
| Not Applicable | Scenario does not apply to the tested implementation |

Never mark a scenario as Pass based only on code review or a successful compilation.

## 15. Initial Acceptance Criteria

The initial end-to-end implementation will be considered successful when:

- Samsung Galaxy A06 can capture and stream its screen to the Samsung T5300.
- Samsung Galaxy A07 can independently capture and stream its screen to the same TV.
- The TV browser can receive and display the video.
- WebRTC establishes a direct local media connection.
- Casting can be started and stopped reliably.
- Both sender devices work with internet connectivity available.
- Both sender devices work without internet connectivity.
- No external TURN relay is required for the demonstrated same-network connection.
- Screen-capture permissions are handled correctly.
- Active screen sharing is clearly indicated to the user.
- Pause, resume, and stop controls behave as specified.
- Android secure-window restrictions are respected without bypass.
- Permission revocation safely terminates screen capture.
- Session interruption does not silently restart screen capture.
- Reconnection requires user confirmation before a new capture session starts.
- Screen content is not recorded or persisted by the application.
- Session resources are released after casting ends.
- Normal application operation does not require USB debugging or USB tethering.
- The personally signed release APK installation process is documented and validated on the target devices.
- No critical stability or resource-cleanup issues remain.

Support for both Android devices must be demonstrated before declaring the initial implementation complete.

No compatibility claims will be made for devices outside the defined testing scope.

## 16. Testing Limitations

Testing one hardware and software configuration does not establish compatibility with all Android devices or television browsers.

Protected-content restrictions, Android version differences, browser limitations, and local network configuration may affect results.

The application cannot guarantee automatic detection of every sensitive application or screen. Testing must distinguish between Android-enforced secure-window protection and privacy controls provided by the application.

Known limitations should be recorded and reflected in compatibility documentation.

## 17. Related Documentation

- [Project README](../README.md)
- [Architecture](ARCHITECTURE.md)
- [Architecture Decision Records](DECISIONS.md)
- [Development Roadmap](ROADMAP.md)
- [Security Guidelines](SECURITY.md)
- [Third-Party Dependencies](THIRD_PARTY.md)
- [Contribution Guidelines](../CONTRIBUTING.md)

---

**Document Status:** Initial Testing Strategy — Established During Repository Initialization.
