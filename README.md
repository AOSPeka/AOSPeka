# Droidora

**Linux meets Android.**

Droidora is an experimental operating system project built around two independent systems: Debian GNU/Linux and LineageOS.

Our goal is to create a unified ecosystem that combines the flexibility of Linux with the versatility of Android, while keeping both systems independent.

## Project Structure

Droidora consists of two main operating systems:

### Droidora Linux
- Based on Debian.
- GNU/Linux environment.
- Independent system kernel and userspace.
- Designed for computers and future ARM devices.

### Droidora Android
- Based on LineageOS.
- Android application compatibility.
- Independent Android environment.
- Designed for smartphones and tablets.

## Architecture

Droidora follows a dual-system architecture.

```text
                 DROIDORA
                     |
          +----------+----------+
          |                     |
    DROIDORA LINUX        DROIDORA ANDROID
          |                     |
        Debian               LineageOS
          |                     |
     GNU/Linux              Android
          |                     |
     Linux Kernel          Android Kernel
```

Both systems maintain their own:
- Kernel and boot process.
- System services.
- Filesystem and system partitions.
- Package management.
- Update mechanisms.

## Development Devices

Initial development targets:

| Device | Architecture | Purpose |
|---|---|---|
| Samsung NP550XDA-KF2BR | x86_64 | Main Linux development platform |
| Samsung Galaxy J2 Pro 2018 (SM-J250M) | ARM64 platform | Android development platform |

## Repository Structure

```text
Droidora/
├── linux/
│   ├── debian/
│   ├── kernel/
│   ├── desktop/
│   └── installer/
├── android/
│   ├── lineageos/
│   ├── device/
│   ├── kernel/
│   └── vendor/
├── bootmanager/
├── branding/
├── documentation/
└── website/
```

## Project Status

**Status: Experimental / Early Development**

Droidora is currently in its initial planning and development stages.

Features, architecture and supported devices may change as development progresses.

## Philosophy

Droidora aims to bring two independent operating systems together under one identity, without sacrificing the characteristics of either platform.

**Two systems. One ecosystem.**

****

## Android Robot Attribution

The Android robot is reproduced or modified from work created and shared by Google and used according to terms described in the Creative Commons 3.0 Attribution License.

Android is a trademark of Google LLC.

The Droidora project is independent and is not affiliated with or endorsed by Google.
