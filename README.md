# Keylogger Detection and Security Analysis System

An advanced, submission-ready, defensive cybersecurity research and malware detection mobile application built for Android using Kotlin, Jetpack Compose, Coroutines, and Room Database.

## Executive Summary

The **Keylogger Detection and Security Analysis System** is designed strictly for cybersecurity education, malware analysis, and defensive security auditing. It empowers users to detect, analyze, and defend against potential keylogger malware vectors on Android—such as accessibility service hooks, untrusted custom Input Method Editors (IMEs), overlay touchjacking, and startup boot persistence receivers.

---

## Key Features

1. **Real-time Security Dashboard**:
   - System threat risk score calculation (0–100%).
   - One-tap Quick Scan and Full System Security Audit.
   - Live protection switches (Accessibility Guard, Keyboard Guard, Overlay Guard).

2. **Keylogger & Process Detector**:
   - Audits active Accessibility Services (`BIND_ACCESSIBILITY_SERVICE`).
   - Audits third-party Input Method Editors (`InputMethodManager`).
   - Audits Overlay Windows (`SYSTEM_ALERT_WINDOW`).
   - Process memory, CPU, digital signature, and risk factor inspection.

3. **File & Artifact Scanner**:
   - Heuristic signature auditing on target folders (Downloads, Temp, APKs).
   - Real-time terminal log console output.

4. **Startup & Boot Manager**:
   - Detects applications registered with `RECEIVE_BOOT_COMPLETED`.
   - Highlights high-risk autostart persistence entries.

5. **Security Reports & Export**:
   - Persists historical scan reports and threat logs in Room Database (SQLite).
   - Export formatted security diagnostic summaries.

6. **Educational & Academic Research Hub**:
   - Interactive Knowledge Base explaining keylogger vectors.
   - Threat Assessment Quiz with real-time scoring.
   - Complete Architecture Diagrams, Database Schema, Test Cases, and Viva Q&A.

---

## Technology Stack

- **Platform**: Android (Min SDK 24, Target SDK 36)
- **Language**: Kotlin
- **UI Framework**: Jetpack Compose (Material Design 3 - Dark Cyber Theme)
- **Database**: Room Database (SQLite with KSP)
- **Concurrency**: Kotlin Coroutines & Flow
- **Architecture**: MVVM (Model-View-ViewModel) + Repository Pattern

---

## Ethical & Defensive Compliance

This application is **100% defensive**. It does **NOT** contain keylogging, keystroke capture, or spyware capabilities. It functions solely to audit, inspect, detect, and educate.
