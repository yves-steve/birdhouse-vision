# 🐦 Birdhouse Vision

![Raspberry Pi Zero 2 W](https://img.shields.io/badge/-Raspberry%20Pi%20Zero%202%20W-C51A4A?style=flat-square&logo=raspberry-pi&logoColor=white)
![Python](https://img.shields.io/badge/-Python%203.9+-3776AB?style=flat-square&logo=python&logoColor=white)
![AWS Rekognition](https://img.shields.io/badge/AWS%20Rekognition-E47911?style=flat-square)
![Status](https://img.shields.io/badge/Status-In%20Development-EAB308?style=flat-square)
![License: MIT](https://img.shields.io/badge/License-MIT-2EA44F?style=flat-square)

<!-- TODO: Add photo of birdhouse setup once built -->
<!-- ![Birdhouse Camera](docs/images/birdhouse-hero.jpg) -->

A privacy-first, solar-powered bird camera built with Raspberry Pi, motion-triggered night vision, local NAS storage, and optional AWS Rekognition species ID — *watching birds watch my birdhouse without paying for someone else's cloud.*

**Jump to:** [How It Works](#how-it-works) · [Quick Start](#quick-start) · [Documentation](#documentation) · [Roadmap](#roadmap) · [FAQ](#faq)

### At a Glance

| Area | Design |
| :--- | :--- |
| **Capture & Night Vision** | 12MP NoIR Camera Module 3 triggered by a PIR motion sensor, with motion-activated 850nm IR LEDs for wildlife-friendly night capture |
| **Solar & Weatherproofing** | 50W solar panel, MPPT controller, and 12V battery (4–7 days winter autonomy) inside an IP67 enclosure built for Finnish winters |
| **Privacy-First Storage** | 15m WiFi link to an indoor Raspberry Pi 4 NAS with a 1TB SSD (~500k local images; no drilling cables through exterior walls) |
| **Optional Cloud AI** | Modular species ID via AWS Rekognition — swappable for GCP, Azure, local TFLite, or turned off completely |
| **Budget** | ~€500–510 one-time hardware · ~€10–20/year electricity (indoor NAS Pi 4 + optional AWS) |

---

## How It Works

```mermaid
flowchart LR
    subgraph OUTDOOR["Outdoor (Birdhouse)"]
        SOLAR["50W solar panel"] --> MPPT["MPPT controller"]
        MPPT --> BATTERY["12V battery"]
        BATTERY --> BUCK["12V-to-5V buck converter"]
        BUCK --> PI["Camera Pi<br/>Pi Zero 2 W<br/>NoIR camera · PIR sensor · IR LEDs"]
    end

    subgraph HOME["Home (Indoor)"]
        ROUTER["Home router"]
        NAS["NAS Pi 4<br/>8GB RAM · 1TB SSD"]
    end

    subgraph CLOUD["Optional cloud"]
        AWS["AWS S3 / Rekognition"]
    end

    PI -->|WiFi · 15m range| ROUTER
    ROUTER -->|Ethernet| NAS
    NAS -->|Optional cloud upload| AWS
```

*PIR motion triggers the solar-powered Pi Zero 2 W (and IR LEDs at night) → NoIR camera captures → transfers over WiFi to the indoor Pi 4 NAS → optional AWS Rekognition identifies the species.*

---

## Quick Start

**Prerequisites:** Raspberry Pi Zero 2 W with Camera Module 3 NoIR · Python `3.9+` · AWS account *(optional, Free Tier works for testing)*

```bash
git clone https://github.com/yves-steve/birdhouse-vision.git
cd birdhouse-vision
pip install -r requirements.txt

# Test camera capture (on Raspberry Pi)
python src/capture/camera.py
```

📖 **Full OS, WiFi & GPIO wiring guide:** [docs/SETUP.md](docs/SETUP.md)

### Project Layout

| Path | Purpose |
| :--- | :--- |
| `src/capture/` · `src/detection/` · `src/upload/` | Camera capture, PIR + IR LED control, and optional NAS/cloud upload |
| `scripts/camera/` · `scripts/nas/` | Automation scripts for the outdoor camera Pi and indoor NAS Pi |
| `config/examples/` · `systemd/` | Configuration templates and systemd service/timer units |
| `docs/` | Hardware BOM, setup, birdhouse build, cost tracking, and WiFi analysis |

---

## Documentation

| Document | What's Inside |
| :--- | :--- |
| [docs/SETUP.md](docs/SETUP.md) | Complete setup guide: OS flashing, WiFi config, and GPIO wiring |
| [docs/HARDWARE.md](docs/HARDWARE.md) | Full BOM with Finnish supplier links and component notes |
| [docs/BIRDHOUSE.md](docs/BIRDHOUSE.md) | Physical birdhouse options, DIY guides, and battery placement |
| [docs/COSTS.md](docs/COSTS.md) | Itemized budget tracking and totals |
| [docs/WIFI_VS_ETHERNET.md](docs/WIFI_VS_ETHERNET.md) | WiFi vs. PoE deployment and 15m signal analysis |

---

## Roadmap

| Phase | Status | Scope |
| :--- | :--- | :--- |
| Hardware Research | ✅ Done | Component selection, WiFi vs. PoE analysis |
| Camera Module | ✅ Done | NoIR camera with night-vision capability |
| Solar Power System | ✅ Done | 50W panel, 12V battery, MPPT controller |
| Motion Detection | 🔄 In Progress | PIR sensor + relay for IR LED control |
| WiFi Upload | ⏳ Planned | Image transfer to home NAS / cloud |
| AWS Integration | ⏳ Planned | Rekognition species ID *(optional)* |
| Web Gallery | ⏳ Planned | Browse captured images |
| Notifications | ⏳ Planned | Telegram / email alerts |
| Statistics | ⏳ Planned | Bird visit patterns dashboard |

---

## FAQ

<details>
<summary><strong>Why WiFi instead of PoE Ethernet?</strong></summary>

- No cable routing through exterior building walls
- 15m unobstructed distance gives strong, reliable WiFi signal
- Easy to relocate the birdhouse without re-running cable
- Solar power removes the need for PoE power delivery
- Full analysis in [docs/WIFI_VS_ETHERNET.md](docs/WIFI_VS_ETHERNET.md)

</details>

<details>
<summary><strong>Why Pi Zero 2 W instead of Raspberry Pi 4?</strong></summary>

- ~80% lower power draw (15Wh/day vs. 73Wh/day), allowing a 50W solar panel instead of 100W
- Plenty of headroom for camera capture and motion detection
- €117 cheaper total system cost and small enough to fit cleanly in the enclosure

</details>

<details>
<summary><strong>Does it work at night?</strong></summary>

Yes — the NoIR (no infrared filter) camera paired with motion-activated 850nm IR LEDs captures clear black-and-white night images. 850nm IR light doesn't disturb birds.

</details>

<details>
<summary><strong>Can I use a different AI service (or none at all)?</strong></summary>

Yes — the pipeline is modular. Swap AWS Rekognition for Google Cloud Vision, Azure Computer Vision, local TensorFlow Lite inference, or skip AI entirely and just archive photos locally.

</details>

<details>
<summary><strong>What birds can it identify?</strong></summary>

AWS Rekognition recognizes most common bird species when given clear, well-framed shots (including night-vision captures).

</details>

<details>
<summary><strong>How long does the battery last?</strong></summary>

With a 50W panel and 12V 10Ah battery:
- **Summer (May–Aug):** Continuous operation with surplus charging
- **Winter (Dec–Jan):** 4–7 days autonomy even without sun (motion-activated IR LEDs average ~30 min/night)

</details>

---

## Contributing & CI Security

Issues, docs improvements, and PRs are welcome. All pull requests automatically run **ShellCheck** and a malicious-pattern scanner (checking for unsafe downloads, RCE, credential theft, obfuscated commands, or system modifications) across `.sh` and `.bash` files — expected false positives (such as legitimate SSH commands) are reviewed manually during PR review.

---

**License:** [MIT](LICENSE) · **Thanks:** [Raspberry Pi Foundation](https://www.raspberrypi.org/), [picamera2](https://github.com/raspberrypi/picamera2) maintainers, and the Finnish bird-watching community.
