# Hi, I'm Frank Huang — Co-Founder & Product/Systems Builder at MiraMiga

Building **MiraMiga** (*"Everything you see has a soul"*) — a palm-sized ESP32-S3 AI companion console, procedural 2D companion engine, collectible physical NFC Soul Cartridges, and low-latency realtime voice cloud.

### Featured Project
- **Official Project Showcase & Architecture Site:** [https://huangxx141-creator.github.io/miramiga/](https://huangxx141-creator.github.io/miramiga/)
- **Project Documentation Repository (Zero-Code Public Overview):** [https://github.com/huangxx141-creator/miramiga](https://github.com/huangxx141-creator/miramiga)
- **Live Web App (CN Production, 1-Click Guest Mode):** [https://animara.cc](https://animara.cc)

### What We Build
- **Embedded Hardware & Firmware (ESP32-S3 / ESP-IDF 5.5 / C & C++):** 1.54" 240x240 ST7789 LCD @ 80 MHz SPI, Q8 alpha-weighted bilinear 2D rendering, 1536x240 tiled TF scrolling worlds (<=4 cached tiles), ES8311 + ES7210 24 kHz full-duplex audio, UART ATNFC magnetic dock, NimBLE Core-1 provisioning, and fail-closed SHA-256 TF/OTA packaging.
- **Procedural 2D Kinematics:** Pure-2D locomotion baker driving 128 heads x 128 bodies (16,384 combinations) across 16 species profiles, including zero-slip 4-beat quadruped gaits and 56 delayed tail chains.
- **Realtime Voice & Memory Cloud (Node.js / TypeScript):** Resident MQTT control + on-demand `opus-udp-v3` audio with minor packet-loss commit tolerance, speculative LLM launch gate, adaptive reasoning tiers, memory fact evidence filtering, and 7 official Physical NFC Figure skill engines.

*Note: MiraMiga's core firmware and cloud software are proprietary (**All Rights Reserved — Not Open Source**) and maintained in private repositories. A sanitized, runnable C++/ASan+UBSan and TypeScript technical review archive is available privately for authorized program reviewers.*
