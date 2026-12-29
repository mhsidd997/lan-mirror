# LanMirror — Development Setup

## 1. Purpose

This document describes the development environment, required tools, Android SDK configuration, and validation procedure for building and deploying LanMirror.

The instructions reflect the environment successfully validated during the LMR-002 development environment validation task.

**Document Status:** Initial Development Environment — Validated on Samsung Galaxy A06

## 2. Development Environment

### 2.1 Operating System

| Component | Validated Environment |
|---|---|
| Operating System | Windows 11 Pro |
| Display Version | 26H2 |
| OS Version | 10.0.26300 |
| OS Build | 26300.10253 |
| Architecture | 64-bit |

### 2.2 Development Tools

| Component | Validated Version |
|---|---|
| IDE | Visual Studio Community 2026 |
| Visual Studio Version | 18.13.2 |
| Visual Studio Build | 18.13.12514.329 |
| .NET SDK | 11.0.101 |
| Additional .NET SDK | 11.0.100 |
| MSBuild | 18.12.4 |
| JDK | Microsoft OpenJDK 21.0.13.1 |

### 2.3 .NET Workloads

The following workloads were installed:

| Workload | Purpose |
|---|---|
| android | Android application development |
| maui-windows | .NET MAUI Windows development |
| ios | iOS development workload |
| maccatalyst | Mac Catalyst development workload |

The Android workload is required for the initial LanMirror implementation.

Other workloads are recorded because they were present in the validated development environment; they are not requirements for the initial Android-only project.

### 2.4 Android SDK

| Component | Validated Version |
|---|---|
| Android SDK Platform | API 36 |
| Android Build Tools | 37.0.0 |
| Android Platform Tools | 37.0.1 |
| Android Command-line Tools | 21.0 |
| Android NDK | 27.2.12479018 |

The MAUI Android build also successfully resolved its Android 37.0 target platform.

SDK installation and registration details may vary between development environments.

## 3. Required Environment Configuration

### 3.1 Java Development Kit

Install a compatible JDK supported by the selected .NET Android toolchain.

The validated environment uses Microsoft OpenJDK 21.

Configure the `JAVA_HOME` environment variable to point to the JDK installation directory.

Verify the installation:

```powershell
java --version
javac --version
$env:JAVA_HOME
```

Both Java commands should execute successfully.

### 3.2 Android SDK

Install the Android SDK and the required command-line tools, platform tools, build tools, and Android platform packages.

Configure the `ANDROID_HOME` environment variable to point to the Android SDK directory.

Verify:

```powershell
$env:ANDROID_HOME
```

Verify ADB availability:

```powershell
adb version
```

If ADB is not recognized, add the Android SDK `platform-tools` directory to the system or user `PATH`.

### 3.3 SDK Licenses

Accept the required Android SDK licenses:

```powershell
sdkmanager --licenses
```

Confirm that the license acceptance process completes successfully.

## 4. Visual Studio Configuration

Install Visual Studio with the required .NET MAUI development components.

Verify that:

- Visual Studio launches successfully.
- The .NET MAUI workload is available.
- Android development components are installed.
- The Android SDK is detected.
- The JDK is detected by the development environment.

After changing environment variables, restart Visual Studio and its developer terminals so they receive the updated configuration.

## 5. Verify the Development Toolchain

Run the following commands in PowerShell:

```powershell
dotnet --info
dotnet workload list
dotnet --list-sdks
dotnet --list-runtimes
```

Verify that the expected .NET SDK and Android workload are available.

Check the Java installation:

```powershell
java --version
javac --version
```

Check the Android SDK and ADB:

```powershell
sdkmanager --list_installed
adb version
```

The installed package versions should satisfy the requirements of the selected .NET Android target framework.

## 6. Physical Android Device Setup

The Samsung Galaxy A06 is the first physical Android device used for development environment validation. Additional Android device compatibility testing is planned for the Samsung Galaxy A07 and Xiaomi Redmi 12C.

Before deploying an application:

1. Enable Developer Options on the Android device.
2. Enable USB debugging.
3. Connect the device to the development computer using USB.
4. Approve the USB debugging authorization prompt.
5. Verify that ADB recognizes the device.

Run:

```powershell
adb devices
```

The connected device should appear with the status `device`.

Do not publish device serial numbers or other private device identifiers in project documentation.

## 7. MAUI Android Build and Deployment Validation

A temporary MAUI project can be used to verify the development toolchain independently of the LanMirror implementation.

The validation project should remain outside the repository.

### 7.1 Create a Temporary MAUI Project

```powershell
$testRoot = Join-Path $env:TEMP "LanMirror.EnvironmentCheck"

dotnet new maui `
    --name LanMirror.EnvironmentCheck `
    --output $testRoot
```

### 7.2 Restore Dependencies

```powershell
$project = Join-Path $testRoot "LanMirror.EnvironmentCheck.csproj"

dotnet restore $project
```

### 7.3 Build the Android Target

```powershell
dotnet build $project -f net11.0-android
```

A successful build confirms that the selected MAUI Android target can be compiled using the installed toolchain.

### 7.4 Install and Deploy to a Physical Device

Connect and authorize the Android device before deployment.

Use the .NET Android `Install` target:

```powershell
dotnet build $project `
    -t:Install `
    -f net11.0-android `
    "-p:AndroidSdkDirectory=$env:ANDROID_HOME" `
    "-p:JavaSdkDirectory=$env:JAVA_HOME"
```

This is the recommended Debug deployment procedure when Android Fast Deployment is enabled.

**Important:** Do not build a Fast Deployment Debug APK and assume it can be installed independently using `adb install`. Fast Deployment can keep managed assemblies outside the APK and deploy them separately through the .NET installation process.

### 7.5 Launch Verification

Confirm that the application launches and remains running on the Android device.

The following commands can be used to launch the application and check its process:

```powershell
$adb = Join-Path $env:ANDROID_HOME "platform-tools\adb.exe"
$package = "com.companyname.lanmirror.environmentcheck"

& $adb shell monkey -p $package 1

Start-Sleep -Seconds 5

& $adb shell pidof $package
```

A running process and successful visual launch indicate that the basic build and deployment workflow is functioning.

## 8. Validated Environment Results

The following results were established during LMR-002:

| Validation | Result |
|---|---|
| Windows development environment | Pass |
| Visual Studio installation | Pass |
| .NET SDK availability | Pass |
| MAUI Android workload | Pass |
| JDK installation | Pass |
| Android SDK availability | Pass |
| Android SDK licenses | Pass |
| ADB connectivity | Pass |
| Temporary MAUI project creation | Pass |
| MAUI Android build | Pass |
| Physical Android installation | Pass |
| Application launch on Samsung Galaxy A06 | Pass |
| Application remains running | Pass |

### 8.1 Device Validation

| Device | Validation Status |
|---|---|
| Samsung Galaxy A06 | MAUI build, installation, and launch validated |
| Samsung Galaxy A07 | Pending — planned follow-up |
| Xiaomi Redmi 12C | Pending — planned follow-up |
| Samsung T5300 40-inch Smart TV | Not tested as part of LMR-002 |

## 9. Known Limitations

The successful environment validation establishes that the current development toolchain can build and deploy a basic .NET MAUI Android application to the Samsung Galaxy A06.

It does not establish that the following capabilities work:

- Android screen capture using MediaProjection.
- Video encoding using Android MediaCodec.
- Native WebRTC integration.
- Local HTTP or WebSocket hosting.
- Communication with the Samsung T5300.
- TV browser WebRTC compatibility.
- End-to-end screen mirroring.

These capabilities require separate technical feasibility and implementation testing.

Samsung Galaxy A07 and Xiaomi Redmi 12C validation remain outstanding and are planned as follow-up device compatibility tests.

## 10. Development Environment Troubleshooting

### Android Device Not Detected

Check:

```powershell
adb devices
```

If the device is not listed:

- Verify the USB connection.
- Confirm USB debugging is enabled.
- Approve the debugging authorization prompt.
- Restart the ADB server if necessary.

```powershell
adb kill-server
adb start-server
adb devices
```

### Java Not Detected

Check:

```powershell
$env:JAVA_HOME
java --version
javac --version
```

Ensure `JAVA_HOME` points to the JDK installation directory and its `bin` directory is available in `PATH`.

Restart the terminal or Visual Studio after changing environment variables.

### Android SDK Not Detected

Check:

```powershell
$env:ANDROID_HOME
sdkmanager --list_installed
adb version
```

Verify that the SDK path and required components are installed.

### Application Fails During Debug Deployment

Use the .NET Android installation target rather than manually installing a Fast Deployment Debug APK.

```powershell
dotnet build $project -t:Install -f net11.0-android
```

If the issue persists, inspect Android logs:

```powershell
adb logcat -b crash -d -v threadtime
```

## 11. Related Documentation

- [Project README](../README.md)
- [Architecture](ARCHITECTURE.md)
- [Development Roadmap](ROADMAP.md)
- [Technical Decisions](DECISIONS.md)
- [Testing Strategy](TESTING.md)
- [Security Guidelines](SECURITY.md)
- [Third-Party Dependencies](THIRD_PARTY.md)
- [Contribution Guidelines](../CONTRIBUTING.md)

---

**Document Status:** Initial Development Environment — Validated on Samsung Galaxy A06
**Related Task:** LMR-002 — Development Environment Validation
