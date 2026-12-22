# Gary Zhu · pasariga

[简体中文](README.zh-CN.md)

Computer science student building productivity tools and reproducible Chinese NLP workflows.

## Apps and downloads

| Project | What it does | Get it |
| --- | --- | --- |
| [Token Monitor](https://github.com/pasariga/token-monitor) | A local Windows widget for Codex, Antigravity, Claude Code, and Gemini CLI. Filter usage by client, model, and period. **Rust · Win32 · SQLite** | [Windows installer](https://github.com/pasariga/token-monitor/releases/download/v1.2.0/TokenMonitor-1.2.0-win-x64-Setup.exe) · [Portable ZIP](https://github.com/pasariga/token-monitor/releases/download/v1.2.0/TokenMonitor-1.2.0-win-x64-Portable.zip) |
| [Snapline](https://github.com/pasariga/snapline) | A screenshot shelf. Windows stable supports annotation and copying recognized text; use a preview to order images, add captions and export to Word. | [Windows stable](https://github.com/pasariga/snapline/releases/tag/v1.6.2-windows.2) · [Windows preview](https://github.com/pasariga/snapline/releases/tag/v1.7.0-windows.preview.1) · [macOS preview](https://github.com/pasariga/snapline/releases/tag/v1.7.0-macos.preview.1) · [Debian preview](https://github.com/pasariga/snapline/releases/tag/v1.7.0-linux.preview.2) |
| [Dayline](https://github.com/pasariga/Dayline) | A HarmonyOS planning app. Break deadlines into tasks, check daily capacity, and track focus time. **ArkTS · HarmonyOS** | [Product overview and screenshots](https://github.com/pasariga/Dayline#readme) |

## Research

| Project | What it does | Get it |
| --- | --- | --- |
| [ONNX TilePlan](https://github.com/pasariga/onnx-tileplan) | Experimental coordinate planner for a narrow family of local image ONNX graphs: derives input, crop and destination rectangles; not an inference runtime. **Python · ONNX · MIT** | [Quickstart](https://github.com/pasariga/onnx-tileplan#readme) · [0.1.0a2 prerelease](https://github.com/pasariga/onnx-tileplan/releases/tag/v0.1.0a2) |
| [OpenEssayScore](https://github.com/pasariga/OpenEssayScore) | A reproducible CPU-based Chinese essay scoring toolkit with a native 0–10 scale and a synthetic quickstart. **Python · scikit-learn · TF-IDF · Ridge** | [Synthetic quickstart](https://github.com/pasariga/OpenEssayScore/blob/main/docs/synthetic-quickstart.md) · [0.1.2 wheel and source archive](https://github.com/pasariga/OpenEssayScore/releases/tag/v0.1.2) |
| [Power Grid Security](https://github.com/pasariga/power-grid-security) | A Vue and FastAPI dashboard for synthetic power grid traffic. Replay 100,000 records, compare three independently implemented whitelist matchers across 14 scenarios, and inspect burst alerts. Includes automated tests and reproducible benchmarks. | [Download v1.0.0](https://github.com/pasariga/power-grid-security/releases/download/v1.0.0/power-grid-security-v1.0.0.zip) · [Technical docs](https://github.com/pasariga/power-grid-security/blob/v1.0.0/docs/benchmarking.md) |

## Guides and practice

| Project | What it does | Get it |
| --- | --- | --- |
| [AWS Lightsail VPS Guide](https://github.com/pasariga/aws-lightsail-vps-guide) | A field guide to provisioning a Linux instance, verifying SSH access, and operating services with systemd. **AWS Lightsail · Linux · OpenSSH** | [Read the guide](https://github.com/pasariga/aws-lightsail-vps-guide#readme) |
| [IdeaProjects](https://github.com/pasariga/IdeaProjects) | Java practice archive covering OOP, JDBC, Servlets, Spring Boot, and MyBatis. | [Browse modules](https://github.com/pasariga/IdeaProjects#readme) |

## In use

<a href="https://github.com/pasariga/Dayline#readme"><img width="350" src="https://raw.githubusercontent.com/pasariga/Dayline/main/assets/tablet-dashboard.jpg" alt="Dayline running in its HarmonyOS tablet layout"></a>
<a href="https://github.com/pasariga/snapline#readme"><img width="350" src="https://raw.githubusercontent.com/pasariga/snapline/main/docs/windows-shelf.jpg" alt="Snapline Windows screenshot shelf in use"></a>
<a href="https://github.com/pasariga/token-monitor#readme"><img width="350" src="https://raw.githubusercontent.com/pasariga/token-monitor/main/docs/widget.png" alt="Token Monitor running on Windows with synthetic usage records"></a>
<a href="https://github.com/pasariga/power-grid-security#readme"><img width="350" src="https://raw.githubusercontent.com/pasariga/power-grid-security/v1.0.0/docs/images/01-overview.png" alt="Power Grid Security dashboard after replaying synthetic traffic"></a>

Snapline is based on Mohammed Abu Jubara and contributors’ [Snapline](https://github.com/mohabujubara/snapline), derived from Alejandro Buján Pampín’s [Tendedero](https://github.com/alejandrobujan/tendedero). Token Monitor builds on [TokenUsageInsights](https://github.com/doggy8088/TokenUsageInsights) for parts of its Codex and Antigravity parsers. Each repository contains its credits and licensing details. Dayline’s repository contains public product materials.
