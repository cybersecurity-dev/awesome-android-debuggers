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
    <a href="https://www.youtube.com/@CyberThreatDefence"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/youtube.svg" alt="YouTube"></a>
    &nbsp;
    <a href="https://cyberthreatdefence.com/my_awesome_lists"><img height="20" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/blog.svg" alt="My Awesome Lists"></a>
    <img src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/bar.gif">
</p>



## 📖 Contents
- [My Other Awesome Lists](#my-other-awesome-lists)
- [Contributing](#contributing)
- [Contributors](#contributors)

### My Other Awesome Lists
You can access the my other awesome lists [here](https://cyberthreatdefence.com/my_awesome_lists)

### Contributing
[Contributions of any kind welcome, just follow the guidelines](contributing.md)!

### Contributors
[Thanks goes to these contributors](https://github.com/cybersecurity-dev/awesome-android-debuggers/graphs/contributors)!

### License
[![CC0](http://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](http://creativecommons.org/publicdomain/zero/1.0)

[🔼 Back to top](#awesome-android-debuggers-)
