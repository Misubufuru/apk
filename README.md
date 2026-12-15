# V2Ray SlowDNS — starter project

This is an Android Studio Kotlin starter for the requested app UI and configuration workflow.

## Included
- Dark configuration screen modeled on the supplied reference.
- SlowDNS, VMess/VLESS, transport, UUID, DNS, nameserver and public-key fields.
- JSON configuration import/export.
- Android VPN service declaration scaffold.

## Not yet implemented
This is **not a working VPN and does not contain an APK binary**. The CONNECT action intentionally reports that the engines are not integrated. A functional release still requires:
1. A compatible and legally redistributable SlowDNS engine/protocol implementation.
2. Xray-core Android integration for VMess/VLESS.
3. TUN packet forwarding, routing, DNS handling, lifecycle and foreground-service notification.
4. Device testing for ARM64/ARMv7 and verification of the HC SlowDNS wire protocol.

The uploaded HTTP Custom APK contains app code, but the presence of class names alone does not establish the exact wire protocol, engine license, or permission to redistribute its implementation. Do not copy proprietary code/binaries without authorization.

## Build
Open this folder in Android Studio (Giraffe or newer), allow Gradle sync, then Build > Build Bundle(s) / APK(s) > Build APK(s).
Requires Android SDK Platform 35 and Android Gradle Plugin 8.7.3.
