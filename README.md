# COOPER

**A hand-built, offline-first AI presence — TARS in spirit, but it sees you, remembers you, and acts on the world.**

> Concept, architecture and capability showcase. This repository presents the *idea and engineering* of COOPER only — **no source code is published**. All rights reserved (see [LICENSE](LICENSE)).

---

## What COOPER is

COOPER is not a gadget that replies. It is a dependable **right hand** — a personal AI that runs **entirely offline** on hardware built and wired by hand. It recognizes its owner the moment he walks in, greets him by name, holds a natural Egyptian-Arabic conversation in **under 1.5 seconds**, jokes with him, remembers what he said last week, searches and controls devices on request, helps with real IT and network work, and — on command — finds him with its camera and drives over, smoothly and cautiously, to stop at his feet.

The hard part was never a single feature. Every capability existed as an **island** — it could see, hear, move, and talk, but each worked alone and undependably. COOPER's real achievement is wiring those islands into **one reliable nervous system** you can trust. This is an architecture-and-reliability project first, a feature project second.

**Beyond TARS, honestly:** it adds the things the film never had — real **perception** (it knows you by face), **memory** (it remembers you across time), **live tools** (it acts on the world), and true **offline autonomy**. It does not pretend to datacenter-scale reasoning or humanoid dexterity — it is an exceptional *home presence*, and honest about the trade.

---

## System architecture

An **edge/brain split** is what makes it feel instant: cheap ESP32 nodes handle real-time I/O at the edge, while a single laptop is a pure "brain" server. They speak over **one clean message bus** — that bus *is* the nervous system.

```mermaid
flowchart TB
    subgraph EDGE["ESP32 edge nodes — instant, real-time I/O"]
      MIC["2x INMP441 MEMS mics<br/>wake word · VAD · beamforming"]
      FACE["ST7789 face<br/>log view + reactive eyes"]
      CAM["ESP32-CAM<br/>the eyes (streams frames)"]
      DIST["Ultrasonic<br/>filtered distance"]
      MOT["Wheels + encoders + IMU<br/>closed-loop PID motion"]
    end
    subgraph BRAIN["Dell Precision 7540 · RTX 3000 (6 GB) · the brain"]
      STT["Streaming STT"]
      LLM["Local LLM<br/>kept warm on the GPU"]
      TTS["Streaming TTS<br/>Egyptian Arabic"]
      VIS["Vision<br/>face recognition + object detection"]
      MEM["Long-term memory<br/>embeddings + vector store"]
      TOOL["Agency & tools<br/>web · weather · IoT · IT tasks"]
    end
    EDGE <-->|"one versioned message bus"| BRAIN
```

**The GPU is the whole game.** Six gigabytes of VRAM cannot hold streaming speech-to-text, a language model, and vision all at once — so COOPER *orchestrates* them by real-time criticality:

- The **conversation trio stays hot and is never evicted** (streaming STT + a quantized LLM, roughly 4 GB with headroom).
- **Vision is event-loaded** — recognition models load only when the camera has a reason (motion or presence), then release. Never idling in VRAM.
- Everything non-real-time (memory embeddings, vector retrieval, text-to-speech) is pushed to the **CPU at zero VRAM cost**.
- **Thermals feed the scheduler** — the mobile GPU throttles under sustained load, so vision work backs off before the conversation path ever suffers.

---

## The real-time conversation

Nothing is batched — every stage streams into the next. Speech-to-text emits partials while you are still talking; the language model streams tokens, and the instant a full sentence is ready it goes to speech; sentence one is spoken while sentence two synthesizes. It supports **barge-in** (you can interrupt), and a short pre-rendered filler masks the model's first-token delay.

```mermaid
flowchart LR
    S["End of speech<br/>VAD ~0.5 s"] --> T["Speech to text<br/>~0.3 s"] --> L["LLM first token<br/>~0.35 s"] --> P["First spoken sentence<br/>~0.3 s"] --> A["First audio out<br/>~1.2 – 1.5 s"]
```

| Stage | Target |
| :-- | :-- |
| Endpoint (voice-activity detection) | <= 0.5 s |
| Speech to text (GPU) | <= 0.3 s |
| Language model, first token (warm) | <= 0.35 s |
| First spoken sentence | <= 0.3 s |
| **First audio out** | **~1.2 – 1.5 s** |

---

## Capabilities (the pillars)

- **Presence — the conversation.** Snappy, streaming, interruptible, in natural Egyptian Arabic.
- **Hearing — the wake word.** A two-microphone array with beamforming, a clean audio front end (limiter, high-pass filtering, vibration isolation), and an in-environment-trained wake model.
- **The face.** A state-driven ST7789 display: an always-on telemetry log that doubles as debugging, plus amplitude-reactive eyes that come alive only while speaking. Double-buffered, on its own real-time task so visuals never starve the audio.
- **Perception — where it beats TARS.** The camera is the eye; the laptop is the visual cortex. Trained face recognition knows its owner and friends by name; object detection understands the room. It emits perception events to the language model ("he just walked in") and drives eye gaze.
- **Distance.** Filtered, non-blocking ultrasonic sensing with proper level shifting — a dependable distance used for the safety stop.
- **Motion — from toy to controlled.** Wheel encoders, an IMU, PID control, and acceleration ramping turn jerky open-loop wheels into smooth, precise, cautious movement.
- **Come to me / follow.** Sensor fusion: the camera gives direction (and confirms *who*), ultrasonic gives distance, motion approaches smoothly and stops at a safe gap — keeping its owner centered in frame.
- **Memory that knows you.** A persistent, CPU-side long-term profile — preferences, people, life events, recurring topics — retrieved to ground replies and drive reminders, privately scoped to the home.
- **Agency & tools.** A clean, time-boxed tool interface the model can call: time and date offline, weather and web search online (degrading gracefully), IoT control over a 433 MHz RF node, and a genuine **IT / network work partner** on the LAN — with multi-step chains that never stall the conversation.
- **Personality — the soul.** Humor and timing, proactive behavior fed by memory and perception, and genuine, continuous chat rather than canned replies.

---

## Design doctrine

Reliability is engineered into every subsystem: non-blocking loops (no stalls), every sensor filtered with outlier rejection, feedback loops over open-loop control, graceful degradation with explicit in-character error states, and **telemetry on every boundary** — the same telemetry that feeds the face's log view. Everything is **measured, never tuned by feel**: a benchmark harness replays fixed utterances and reports median and p95 latency.

**Offline-first is a hard rule** — the core loop runs with the network unplugged; online features enhance but never hard-depend.

---

## Hardware

| Part | Role |
| :-- | :-- |
| Dell Precision 7540 — RTX 3000 (6 GB), i9-9880H, 32 GB | The brain |
| ESP32-S3 | Face, ears, voice, sensor hub |
| 2x INMP441 (I2S MEMS) | Ears (beamforming array) |
| ST7789 | The face screen |
| ESP32-CAM | The eyes |
| Ultrasonic sensor | Distance |
| Wheels + drivers (+ encoders, IMU) | The body |
| ESP32-C3 RF node (433 MHz) | Hands — real-world control |

Cost-conscious and module-agnostic, sourced from locally-stockable parts.

---

## Roadmap

- **Phase 0 — Presence:** conversation + wake word + face. The foundation; nothing else until it feels alive.
- **Phase 1 — Perception:** recognize owner and friends, and objects.
- **Phase 2 — Memory:** long-term profile and reminders.
- **Phase 3 — Agency:** RF control, tools, IT and analysis partner.
- **Phase 4 — Embodiment:** dependable motion, then follow / come-to-me.
- **Phase 5 — Personality & autonomy:** humor, proactivity, real conversation.

---

## What "done" looks like

COOPER recognizes its owner when he walks in, greets him by name, holds a sub-1.5-second natural Egyptian-Arabic conversation with eyes that talk back, jokes with him, remembers what he said last week and reminds him, searches the web and controls a device on request, helps with his IT and network work, and — on command — locates him with camera and ultrasonic and drives over smoothly to stop at his feet. Offline-first, dependable, and built by hand. That is past TARS.

---

*Proprietary. Published for demonstration only — see [LICENSE](LICENSE). No source code, models, or hardware designs are included in this repository.*
