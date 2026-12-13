# Personal Voice Assistant for Android

> An always-listening voice assistant built from scratch with **Flutter** and **native Android (Java)**.
> Say the configured wake word followed by a command, and the assistant acts and responds out loud.
> Uses free APIs and services; no paid API subscriptions or custom/bundled machine-learning models.

![Platform](https://img.shields.io/badge/platform-Android-3DDC84?logo=android&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?logo=flutter&logoColor=white)
![Native](https://img.shields.io/badge/Native-Java-ED8B00?logo=openjdk&logoColor=white)
![Status](https://img.shields.io/badge/status-active%20development-blue)
![Code](https://img.shields.io/badge/source-private-lightgrey)

> **About this repository:** the source code is kept in a private repository. This page documents what the project does, how it is designed, and the engineering decisions behind it. A live walkthrough or code review is available on request — see [Contact](#contact).

---

## Table of contents

- [Overview](#overview)
- [Screenshots and demo](#screenshots-and-demo)
- [Features](#features)
- [Example commands](#example-commands)
- [How it works](#how-it-works)
- [Tech stack](#tech-stack)
- [Engineering challenges and decisions](#engineering-challenges-and-decisions)
- [Privacy and design principles](#privacy-and-design-principles)
- [Current status and known limitations](#current-status-and-known-limitations)
- [Roadmap](#roadmap)
- [What I learned](#what-i-learned)
- [Contact](#contact)

---

## Overview

I built this personal voice assistant to understand how assistants like Google Assistant work under the hood, from the speech loop to phone integrations.

A single continuous speech-recognition loop waits for the wake word. Each command is cleaned up, interpreted, routed to the right handler, and answered with spoken and written replies. Phone-level features (notifications, alarms, calls, music, torch, volume) are handled by native Java services connected to the Flutter app.

**Goals**

- Control the phone completely by voice, hands-free.
- Run on free services only, with no subscriptions and no paid APIs.
- Stay reliable: every misrouted command becomes a test case so it never comes back.
- Keep locally stored personal data on the device; online queries are sent to the relevant third-party services when those features are used.

---

## Screenshots and demo

| Home screen (orb) | Conversation | Tech answer card |
|---|---|---|
| ![Home screen](screenshots/home.jpg) | ![Conversation](screenshots/chat.jpg) | ![Tech answer card](screenshots/tech-card.jpg) |

**Demo video:** Not currently published.

---

## Features

### Phone control
- Call contacts and open WhatsApp chats or send WhatsApp messages by voice
- Open apps; control torch, volume, ringer mode (silent / vibrate / normal)
- Open Wi-Fi, Bluetooth, battery and system settings
- Report battery level and charging state, missed calls, storage and RAM

### Notifications
- Read new WhatsApp and Gmail notifications aloud
- Per-sender message counts and smart summaries
- Announce incoming callers

### Time and reminders
- Alarms and reminders by voice, with natural times ("7:30 pm", "tomorrow")
- Countdown timers and a **sleep timer** ("pause music after 20 minutes")
- Calendar events and a scheduled daily briefing

### Music
- Play, pause, next, previous, stop, volume control
- "What's playing" through Android media sessions

### Memory
- **Voice notes**: take, read and clear notes
- **Personal dictionary**: "remember my locker number is 42" and recall it later
- **Relationship memory**: "John is my best friend" → "Your best friends are John and Rahul"
- A keyword-scored memory that answers from stored facts before searching the web

### Answers and utilities
- Factual questions from Wikipedia and DuckDuckGo, spoken back
- Programming questions from the Stack Exchange API, shown as an expandable **tech card** with copyable code
- Unit conversion, currency conversion, word meanings and spelling
- Internet speed test, jokes, facts and small talk

### Assistant identity
- Name, owner, birthday and abilities are defined in one constants file, so renaming the assistant or owner changes every reply automatically.

---

## Example commands

| You say | The assistant does |
|---|---|
| "[wake word], call John" | Looks up the contact and places the call |
| "[wake word], take a note buy milk tomorrow" | Saves a voice note |
| "[wake word], set my alarm for 7 am" | Schedules an alarm |
| "[wake word], pause music after 20 minutes" | Starts a sleep timer |
| "[wake word], any new WhatsApp messages?" | Reads recent notifications |
| "[wake word], what's my battery percentage?" | Speaks battery level and charging state |
| "[wake word], convert 5 km to miles" | Converts and speaks the result |
| "[wake word], how to fix a Gradle build error" | Searches Stack Exchange and shows a code card |
| "[wake word], who is my best friend?" | Answers from stored relationships |

---

## How it works

```mermaid
flowchart LR
    A[Microphone] --> B[Speech recognition loop<br/>wake word detection]
    B --> C[Corrector<br/>fixes likely mishearings]
    C --> D[Understander<br/>works out the intended command]
    D --> E[Command pipeline<br/>keyword detectors]
    E --> F{Handler}
    F -->|Phone, alarms,<br/>notifications, music| G[Native Java services<br/>via MethodChannel / EventChannel]
    F -->|Notes, memory,<br/>conversion, briefing| H[On-device services<br/>SharedPreferences]
    F -->|Questions| I[Free web APIs<br/>Wikipedia · DuckDuckGo · Stack Exchange]
    G --> J[Spoken + written reply]
    H --> J
    I --> J
```

1. **Listen.** A continuous speech loop waits for the wake word, then captures the command.
2. **Correct.** A corrector service fixes words the recognizer probably heard wrong, for example *"whether today"* → *"weather today"*, and normalizes times, numbers and currency.
3. **Understand.** An understander service works out which command was meant and passes the pipeline its standard phrasing, for example *"cancel my alarm"* → *"cancel alarm"*. Noise such as a cough or "um" is dropped.
4. **Route.** A pipeline of keyword detectors picks the handler. Specific commands are checked before generic ones.
5. **Act.** Handlers either run on-device or call native Java services across platform channels.
6. **Reply.** The answer is spoken and shown in the chat.

### Architecture at a glance

| Layer | Responsibility |
|---|---|
| **UI (Flutter)** | Animated orb, conversation list, tech cards, settings drawer |
| **Assistant controller** | State machine (sleeping / awake / listening / processing / speaking) and command handling |
| **Speech layer** | Continuous recognition loop, wake-word logic, text-to-speech |
| **Text layer** | Corrector, understander, normalizer |
| **Command pipeline** | Keyword detectors and command processor |
| **Services** | Notes, personal dictionary, relationships, memory, search, utilities |
| **Native Android (Java)** | Notification listener, alarms, audio, torch, telephony, media sessions |

---

## Tech stack

**App**
- Flutter, Dart
- Provider-style state management with a central assistant controller
- Custom animated orb (single master ticker, quadratic Bézier sphere mesh)

**Native Android**
- Java
- `MethodChannel` and `EventChannel` bridges
- `NotificationListenerService`, `AlarmManager`, `MediaSessionManager`, `AudioManager`, `CameraManager`, telephony state events

**Speech**
- `speech_to_text` (continuous recognition loop)
- `flutter_tts` (spoken replies)

**Storage**
- `SharedPreferences` for notes, personal dictionary, relationships and settings
- Local file storage for the assistant's memory

**Free APIs**
- Wikipedia · DuckDuckGo · Stack Exchange (`search/excerpts`)
- Frankfurter and open.er-api (currency)
- dictionaryapi.dev (word meanings)
- JokeAPI and a public facts API (jokes and facts)

**Quality**
- `flutter_test` regression tests that map spoken phrases to expected commands
- Logcat tracing of routing decisions

---

## Engineering challenges and decisions

**1. Platform restrictions shaped the notification design.**
The first approach read WhatsApp and Gmail with an Accessibility Service. WhatsApp marks its screens `FLAG_SECURE`, and HyperOS restricts accessibility reads, so the service saw empty windows. I moved to a notification-only design, which is more reliable and needs far less invasive permissions.

**2. Command routing: the first match wins.**
With dozens of keyword detectors, one phrase can match several. A command like *"take a note call the doctor"* was being caught by the call detector. Fixing each case by reordering detectors broke other commands.

**3. A correction layer instead of a rewrite.**
Rather than replacing the working pipeline, I added two small services in front of it:
- a **corrector** that fixes likely speech-recognition mistakes (a list of known mishearings plus one-letter slips of command words), and never touches names or message text;
- an **understander** that rewrites ambiguous phrasing into the standard form the pipeline already handles.

Both are single files, easy to extend, and leave the proven pipeline untouched.

**4. Regression tests for voice commands.**
Every misrouted phrase becomes one line in a test list that maps phrase → expected command, so fixes stop breaking other commands.

**5. Web answers that read well.**
Programming questions return HTML-heavy results. I built a search pipeline that strips markup, extracts code blocks, and renders them in an expandable, copyable card instead of reading code aloud.

**6. No models, by choice.**
I considered on-device speech and embedding models and chose rule-based logic first: it is predictable, debuggable, free, and keeps the app small.

---

## Privacy and design principles

- **No SMS reading.** Reading messages aloud could announce one-time passwords, so this feature was deliberately not built.
- **Personal data stays on the device.** Notes, memory and relationships are stored locally.
- **Free services only.** No paid APIs or subscriptions.
- **Personal questions are handled locally where possible.** Queries about "my" things are answered from local memory rather than sent to web search.
- **Least-invasive permissions.** Notification access instead of accessibility scraping.

---

## Current status and known limitations

| Area | Status |
|---|---|
| Wake word and spoken replies | Working |
| Phone control, alarms, timers, notes, memory | Working |
| Notification reading (WhatsApp / Gmail) | Working, only for notifications received while the app is running |
| Web answers and tech cards | Working |
| Utilities (conversion, speed test, jokes, facts) | Working |
| Scheduled daily briefing | Works while the app is open; background version planned |
| "What's playing" | In progress |
| Language | English only |

Speech recognition remains the weakest link. The correction layer reduces its mistakes but cannot remove them.

---

## Roadmap

- [ ] Background-capable scheduled briefing (native alarm)
- [ ] Hindi and mixed-language commands
- [ ] Confirmation prompts for uncertain commands ("Did you mean…?")
- [ ] Learning from user corrections
- [ ] Lowering music volume while listening
- [ ] Optional on-device speech model for noisy environments

---

## What I learned

- Designing a Flutter ↔ native Android bridge with MethodChannels and EventChannels
- Working within Android platform limits (notification access, audio focus, background execution, OEM restrictions)
- Why rule-based command routing needs tests, and how to make it maintainable
- Treating privacy as a design constraint, not an afterthought
- Debugging real-device issues from Logcat

---

## About the developer

**Jaydeep Poojary** · Flutter Developer · Navi Mumbai, India

- Portfolio: https://jaydeep-portfolio-5yb.pages.dev/
- LinkedIn: https://www.linkedin.com/in/jaydeep-poojary-218186279
- GitHub: https://github.com/JaydeepPoojary
- Email: www.jaydeeppoojary2001@gmail.com

The source code for this project is maintained in a private repository. For a walkthrough or code discussion, please reach out through LinkedIn or email.

---

## License

All Rights Reserved.

See [LICENSE](LICENSE) for details.
