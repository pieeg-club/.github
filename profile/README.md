**Full-stack hardware and open software for EEG, EMG, ECG & EOG—ready for the browser, AI, XR, and robotics.**

[Website](https://pieeg.com/) · [Docs](https://docs.pieeg.com/) · [PiEEG Cloud](https://cloud.pieeg.com/) · [Discord](https://discord.gg/RnCdpwbywx) · [Discussions](https://www.pieeg.com/community/discussions)

---

<details>
<summary><strong>Hardware (+16 repositories)</strong> — Raspberry Pi, Jetson, Arduino, Wearable BLE, VR & Kits</summary>

| Device / Repo | Platform / Form Factor | Channels | Interface |
| :--- | :--- | :--- | :--- |
| **[PiEEG-8](https://github.com/pieeg-club/PiEEG)** ([legacy](https://github.com/pieeg-club/EEGwithRaspberryPI)) | Raspberry Pi shield (ADS1299) | 8 ch | SPI |
| **[PiEEG-16](https://github.com/pieeg-club/PiEEG-16)** | Raspberry Pi shield (2× ADS1299) | 16 ch | SPI |
| **[PiEEG-24](https://github.com/pieeg-club/PiEEG-24)** | Raspberry Pi shield | 24 ch | SPI |
| **[JNEEG](https://github.com/pieeg-club/EEG-with-JetsonNano)** | NVIDIA Jetson Nano shield (ADS1299) | 8 ch | SPI |
| **[ardEEG](https://github.com/pieeg-club/ardEEG)** | Arduino UNO R4 WiFi shield | 8 ch | SPI / Wi-Fi |
| **[IronBCI](https://github.com/pieeg-club/ironbci)** | Wearable BCI (STM32 + ADS1299) | 8 / 16 ch | BLE |
| **[IronBCI-32](https://github.com/pieeg-club/ironbci-32)** | High-density BCI (STM32H7 + 4× AD7771) | 32 ch | USB Serial |
| **[MicroBCI](https://github.com/pieeg-club/MicroBCI)** | STM32 NUCLEO-WB55 shield (ADS1299) | 8 ch | BLE |
| **[Octopus 16](https://github.com/pieeg-club/Octopus_16)** | 26 mm dry pogo-pin sensor (ESP32-S3 + 2× ADS131M08) | 16 ch | BLE |
| **[PiEEG XR](https://github.com/pieeg-club/PiEEG_XR_Hardware)** | VR headset dry-electrode face mask (STM32WB + ADS1299) | 8 / 16 ch | BLE |
| **[Aura VR](https://github.com/pieeg-club/Aura_VR)** | Wearable EMG/EEG + 6-axis IMU for VR / VRChat | 4–16 ch | BLE |
| **[OctoBio Kit](https://github.com/pieeg-club/OctoBio-kit)** | Octopus 16 + Arduino STEM & browser lab kit | 16 ch | BLE + USB |
| **[PiEEG Kit](https://github.com/pieeg-club/PiEEG_Kit)** | Home BioLab (EEG, EMG, ECG, EOG, PPG) | 8+ ch | SPI |
| **[EasyEXG](https://github.com/pieeg-club/EasyEXG)** | Analog EMG/ECG/EOG/EEG sensor (Arduino/ESP32/STM32/Pico) | 1 ch | Analog ADC |
| **[BioRon EEG](https://github.com/pieeg-club/BioRon_EEG)** | Open-source dry active EEG electrode (schematics & PCB) | 1 ch | Active |
| **[3D Headset](https://github.com/pieeg-club/ironbci_3D_EEG_Printable_Headset)** | Open 3D-printable EEG headset for IronBCI | — | 3D Print |

</details>

<details>
<summary><strong>Software & Ecosystem (+10 repositories)</strong> — Server, Rust DSP, AI Agents, Robotics, Wearables, hackathons & XR</summary>

| Repository | Description |
| :--- | :--- |
| **[PiEEG-server](https://github.com/pieeg-club/PiEEG-server)** | One-line install server, browser dashboard, `pieeg.js` SDK, recording, WebSocket / LSL / VRChat OSC. |
| **[PiEEG-core](https://github.com/pieeg-club/PiEEG-core)** | Native Rust accelerator for `PiEEG-server` (zero-copy SPI/GPIO & compiled DSP). |
| **[pifeat](https://github.com/pieeg-club/pifeat)** | Rust EEG signal processing and feature extraction library for Raspberry Pi and edge devices. |
| **[PiEEG-agent](https://github.com/pieeg-club/PiEEG-agent)** | Agentic MCP/LLM middleware to query, analyze, and act on live biosignals. |
| **[octoKin](https://github.com/pieeg-club/octoKin)** | Open-source biosignal human-feedback layer for physical AI (ROS 2 / NVIDIA Isaac). |
| **[octoWatch](https://github.com/pieeg-club/octoWatch)** | Garmin Connect IQ watch app for live 16-ch Octopus 16 EEG over BLE. |
| **[bodyPress](https://github.com/pieeg-club/bodyPress)** | Your body writes a journal every day. BodyPress reads it. |
| **[PiEEG-unity](https://github.com/pieeg-club/PiEEG-unity)** | Unity plugin for PiEEG-server — stream live EEG into Unity and build no-code neuro-reactive avatars. |
| **[PiEEG Chrome Extension](https://github.com/pieeg-club/PiEEG-chrome)** | Real-time brain state feedback overlaid on any webpage. |
| **[hello_world_octopus_16](https://github.com/pieeg-club/hello_world_octopus_16)** | Agent-optimized BCI hackathon starter with built-in 250 Hz simulator. |

</details>

<details>
<summary><strong>Resources, Community & Contributing</strong> — Docs, 3D Models, Courses & Support</summary>

- **Docs & Tools:** [docs.pieeg.com](https://docs.pieeg.com/) ([source](https://github.com/pieeg-club/PiEEG-docs)) · [Browser Flasher](https://octobridge.pieeg.com/flash)
- **3D Models:** [Thingiverse](https://www.thingiverse.com/PiEEG/designs) — enclosures, mounts, and headsets
- **Courses:** [Free EEG Courses on Udemy](https://www.udemy.com/user/ildar-rakhmatulin/)
- **Support:** [Discord](https://discord.gg/RnCdpwbywx) · [GitHub Discussions](https://github.com/orgs/pieeg-club/discussions) · [pieeg@pieeg.com](mailto:pieeg@pieeg.com)
- **Contributing:** PRs, issues, datasets, and hardware experiments are welcome across all repositories. Be constructive, stay open, and help move open neurotechnology forward.

</details>

---

> **Safety Notice:** PiEEG devices are for research, education, and engineering only—not certified medical devices. Always operate strictly on battery power when electrodes are attached.
