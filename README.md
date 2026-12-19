<div align="center">
    <p align="center">
        <a href="https://wikipedia.org/wiki/Android_(operating_system)">
          <img width="25%" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/Android.svg" />
        </a>
    </p>

```mermaid
flowchart LR
    ROOT["Android Debuggers and Analysis Toolkit"]

    ROOT --> ENV["1. Device and Emulator Debugging"]
    ROOT --> JAVA["2. Java / Kotlin Debugging"]
    ROOT --> NATIVE["3. Native Code Debugging"]
    ROOT --> RUNTIME["4. Runtime Instrumentation"]
    ROOT --> STATIC["5. APK / DEX Static Inspection"]
    ROOT --> LOGS["6. Logs and System Tracing"]
    ROOT --> NETWORK["7. Network and API Debugging"]
    ROOT --> SECURITY["8. Security and Malware Analysis"]

    ENV --> ADB["ADB: shell / install / pull / forward"]
    ENV --> EMULATOR["Android Emulator / AVD"]
    ENV --> DEVICE["Physical Test Device"]
    ENV --> FASTBOOT["Fastboot: bootloader operations"]

    JAVA --> STUDIO["Android Studio Debugger"]
    JAVA --> JDWP["JDWP: managed breakpoints"]
    JAVA --> LLDBJAVA["Android Studio: mixed Java / native"]
    JAVA --> INSPECT["Layout Inspector / App Inspection"]

    NATIVE --> LLDB["LLDB: C / C++ debugging"]
    NATIVE --> NDK["Android NDK debug symbols"]
    NATIVE --> GDB["GDB: supported custom environments"]
    NATIVE --> TOMBSTONE["ndk-stack / tombstone symbolization"]

    RUNTIME --> FRIDA["Frida: runtime instrumentation"]
    RUNTIME --> OBJECTION["Objection: Frida-based exploration"]
    RUNTIME --> XPOSED["LSPosed / Xposed: framework hooks"]
    RUNTIME --> JVMTI["JVMTI: runtime inspection"]

    STATIC --> JADX["JADX: DEX decompilation"]
    STATIC --> APKTOOL["Apktool: resources / smali"]
    STATIC --> BAKSMALI["baksmali / smali: bytecode"]
    STATIC --> GHIDRA["Ghidra: native .so analysis"]

    LOGS --> LOGCAT["adb logcat: app / system logs"]
    LOGS --> PERFETTO["Perfetto: system tracing"]
    LOGS --> SYSTRACE["Android Studio System Trace"]
    LOGS --> BUGREPORT["adb bugreport / dumpsys"]

    NETWORK --> WIRESHARK["Wireshark / tcpdump: PCAP"]
    NETWORK --> MITMPROXY["mitmproxy / Burp Suite: HTTP(S)"]
    NETWORK --> PROXY["Android Emulator proxy settings"]
    NETWORK --> NETSTATS["Network Inspector / netstats"]

    SECURITY --> MOBSF["MobSF: static / dynamic assessment"]
    SECURITY --> DROZER["drozer: IPC and component testing"]
    SECURITY --> CAPE["Isolated sandbox and behavior capture"]
    SECURITY --> YARA["YARA: extracted file signatures"]

    %% STYLING
    classDef root fill:#17365d,color:#fff,stroke:#17365d,stroke-width:2px
    classDef category fill:#dbeafe,color:#172554,stroke:#2563eb,stroke-width:1.7px
    classDef tool fill:#f8fafc,color:#111827,stroke:#94a3b8,stroke-width:1px

    class ROOT root

    class ENV,JAVA,NATIVE,RUNTIME category
    class STATIC,LOGS,NETWORK,SECURITY category

    class ADB,EMULATOR,DEVICE,FASTBOOT,STUDIO,JDWP,LLDBJAVA,INSPECT tool
    class LLDB,NDK,GDB,TOMBSTONE,FRIDA,OBJECTION,XPOSED,JVMTI tool
    class JADX,APKTOOL,BAKSMALI,GHIDRA,LOGCAT,PERFETTO,SYSTRACE,BUGREPORT tool
    class WIRESHARK,MITMPROXY,PROXY,NETSTATS,MOBSF,DROZER,CAPE,YARA tool
```
# **`Awesome`** Android Debuggers [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
</div>

[![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)]()
[![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?style=for-the-badge&logo=YouTube&logoColor=white)]() 
[![Reddit](https://img.shields.io/badge/Reddit-FF4500?style=for-the-badge&logo=reddit&logoColor=white)]()

<p align="center">
    <a href="https://github.com/cybersecurity-dev/"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/github.svg" alt="GitHub"></a>
    &nbsp;
    <a href="https://www.youtube.com/@CyberThreatDefense"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/youtube.svg" alt="YouTube"></a>
    &nbsp;
    <a href="https://cyberthreatdefence.com/my_awesome_lists"><img height="20" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/blog.svg" alt="My Awesome Lists"></a>
    <img src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/bar.gif">
</p>

```mermaid
flowchart TD
    ROOT["Device and Emulator Debugging"]
    ROOT --> C1["1. Device communication"]
    C1 --> T1_1["adb devices: discover authorized devices"]
    C1 --> T1_2["adb shell: controlled device commands"]
    C1 --> T1_3["adb install / pull / push: app and files"]
    C1 --> T1_4["adb forward / reverse: local port mapping"]
    ROOT --> C2["2. Emulation"]
    C2 --> T2_1["Android Studio AVD Manager"]
    C2 --> T2_2["Android Emulator: API and ABI selection"]
    C2 --> T2_3["Snapshots and disposable emulator data"]
    C2 --> T2_4["Test arm64 / x86_64 compatibility"]
    ROOT --> C3["3. Physical devices"]
    C3 --> T3_1["Dedicated test phone / tablet"]
    C3 --> T3_2["USB debugging and authorization"]
    C3 --> T3_3["Developer options and build information"]
    C3 --> T3_4["Record OS version and security patch"]
    ROOT --> C4["4. Boot and containment"]
    C4 --> T4_1["fastboot: supported bootloader tasks"]
    C4 --> T4_2["Use isolated test Wi-Fi / proxy"]
    C4 --> T4_3["Avoid personal accounts and real data"]
    C4 --> T4_4["Restore clean device image after tests"]
    classDef root fill:#17365d,color:#fff,stroke:#17365d,stroke-width:2px
    classDef category fill:#eef6ff,color:#111827,stroke:#2563eb,stroke-width:2px
    classDef tool fill:#f8fafc,color:#111827,stroke:#94a3b8,stroke-width:1px
    class ROOT root
    class C1,C2,C3,C4 category
    class T1_1,T1_2,T1_3,T1_4 tool
    class T2_1,T2_2,T2_3,T2_4 tool
    class T3_1,T3_2,T3_3,T3_4 tool
    class T4_1,T4_2,T4_3,T4_4 tool
```

## 📖 Contents
- [My Other Awesome Lists](#my-other-awesome-lists)
- [Contributing](#contributing)
- [Contributors](#contributors)


```mermaid
flowchart TD
    ROOT["Network and API Debugging"]
    ROOT --> C1["1. Traffic capture"]
    C1 --> T1_1["Wireshark / tcpdump: PCAP"]
    C1 --> T1_2["Android Emulator network capture"]
    C1 --> T1_3["Capture DNS / TLS / HTTP metadata"]
    C1 --> T1_4["Correlate sockets with app UID"]
    ROOT --> C2["2. HTTP inspection"]
    C2 --> T2_1["mitmproxy: authorized HTTP(S) proxy"]
    C2 --> T2_2["Burp Suite: request / response review"]
    C2 --> T2_3["Test CA trust configuration"]
    C2 --> T2_4["Note certificate pinning limits"]
    ROOT --> C3["3. Platform inspection"]
    C3 --> T3_1["Android Studio Network Inspector"]
    C3 --> T3_2["adb shell dumpsys connectivity"]
    C3 --> T3_3["netstats / UID traffic counters"]
    C3 --> T3_4["Check VPN / proxy / DNS settings"]
    ROOT --> C4["4. Malware behavior"]
    C4 --> T4_1["Isolated DNS / service emulation"]
    C4 --> T4_2["Observe beacon intervals and retries"]
    C4 --> T4_3["Extract domains / IPs / URL paths"]
    C4 --> T4_4["Preserve PCAP with timestamps"]
    classDef root fill:#17365d,color:#fff,stroke:#17365d,stroke-width:2px
    classDef category fill:#eef6ff,color:#111827,stroke:#db2777,stroke-width:2px
    classDef tool fill:#f8fafc,color:#111827,stroke:#94a3b8,stroke-width:1px
    class ROOT root
    class C1,C2,C3,C4 category
    class T1_1,T1_2,T1_3,T1_4 tool
    class T2_1,T2_2,T2_3,T2_4 tool
    class T3_1,T3_2,T3_3,T3_4 tool
    class T4_1,T4_2,T4_3,T4_4 tool
```
##

### My Other Awesome Lists
You can access the my other awesome lists [here](https://cyberthreatdefence.com/my_awesome_lists)

### Contributing
[Contributions of any kind welcome, just follow the guidelines](contributing.md)!

### Contributors
[Thanks goes to these contributors](https://github.com/cybersecurity-dev/awesome-android-debuggers/graphs/contributors)!

### License
[![CC0](http://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](http://creativecommons.org/publicdomain/zero/1.0)

[🔼 Back to top](#awesome-android-debuggers-)
