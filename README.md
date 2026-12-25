<div align="center">

# 🛡️ Monitor-X

**Advanced Security Monitoring Suite — Real-Time AI Threat Detection + AI Chat Assistant**

*Created by D4RK TIG3R*

[![Platform](https://img.shields.io/badge/platform-Windows-0078D6?logo=windows&logoColor=white)](#)
[![Python](https://img.shields.io/badge/python-3.9%2B-3776AB?logo=python&logoColor=white)](#)
[![PyQt5](https://img.shields.io/badge/GUI-PyQt5-41CD52?logo=qt&logoColor=white)](#)
[![License](https://img.shields.io/badge/license-Proprietary-red)](#)
[![Status](https://img.shields.io/badge/status-active-brightgreen)](#)
[![VirusTotal](https://img.shields.io/badge/integration-VirusTotal-394EFF)](#)
[![OpenRouter](https://img.shields.io/badge/AI-OpenRouter-8A2BE2)](#)

</div>

---

## 📖 Overview

**Monitor-X** is a real-time, desktop security monitoring suite built with **PyQt5**. It continuously watches running processes, network activity, startup entries, and kernel-level connections — while an integrated AI layer (via **OpenRouter**) analyzes telemetry live and flags suspicious or malicious behavior. A built-in AI chat assistant has full context of your live system state, so you can ask it questions about any process, connection, or alert in plain English.

---

## ✨ Features

| Tab | Description |
|---|---|
| 🧠 **Processes** | Live process table with continuous AI-based risk scoring |
| 🌐 **Network** | Real-time network connection monitoring with AI flagging |
| 🚀 **Startup** | Inspects startup/autorun entries for persistence threats |
| 📊 **AI Reports** | On-demand deep AI analysis + dedicated Malware Analyzer sub-tab |
| 🚨 **Alerts** | Centralized feed of all flagged/critical findings |
| 🦠 **VirusTotal** | Scan files and URLs directly against the VirusTotal API |
| 🖥️ **System** | System resource stats and health overview |
| ⚙️ **Settings** | Configure API keys, AI models, and scan intervals |
| 🔩 **Kernel (NetProc)** | Deep network/process telemetry: connections, listeners, DNS cache, ARP table, interfaces, routing table, firewall rules |
| 📥 **DL Guard** | Watches download folders and auto-scans new files (VirusTotal + AI) before they can do damage |
| 📝 **Report** | Generates AI-assisted security summary reports |

### Additional Highlights
- 🤖 **Autonomous AI Analysis** — background threads periodically re-analyze processes, network activity, and startup entries and flag risk levels (`CRITICAL` / `HIGH` / `MEDIUM` / `LOW` / `CLEAN`) live.
- 💬 **Context-Aware AI Chat Assistant** — a floating, always-available chat panel that can answer questions using full awareness of your current system state.
- 🦠 **VirusTotal Integration** — file hash lookups, file uploads, and URL scanning.
- 🔐 **Admin-Aware** — detects whether it's running with elevated privileges and prompts for admin rights when needed (registry access, killing protected processes).
- 🎨 **Custom Cyberpunk UI** — fully custom-themed interface (no native OS chrome), including animated tab bar, particle effects, and neon iconography — all assets embedded as base64, no external image files required.
- 🗄️ **Quarantine System** — isolate suspicious files safely instead of deleting them outright.

---

## 🖥️ Requirements

- **OS:** Windows 10/11 (uses `winreg` and `ctypes.windll` — **Windows only**)
- **Python:** 3.9 or higher
- **Privileges:** Administrator rights recommended for full functionality (registry access, terminating system-level processes)

---

## 📦 Installation

```bash
# 1. Clone or download the project
git clone <your-repo-url>
cd monitor-x

# 2. (Recommended) Create a virtual environment
python -m venv venv
venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the application (as Administrator for full functionality)
python Monitor_X.py
```

---

## 🤖 Supported AI Models

Monitor-X routes all AI features through **OpenRouter**, giving you a choice of model per feature (auto-scan, chat, and reports can each use a different one). Tier badges: 🆓 `free` · ⚡ `fast` · 🧠 `smart` · 💪 `power`.

<details>
<summary><b>Google</b></summary>

| Model | Tier |
|---|---|
| Gemini Flash 1.5 | ⚡ fast |
| Gemini Pro 1.5 | 🧠 smart |
| Gemma 4 31B | 🆓 free |
| Gemma 4 26B MoE | 🆓 free |

</details>

<details>
<summary><b>Anthropic</b></summary>

| Model | Tier |
|---|---|
| Claude 3 Haiku | ⚡ fast |
| Claude 3.5 Sonnet | 🧠 smart |
| Claude 3 Opus | 💪 power |

</details>

<details>
<summary><b>OpenAI</b></summary>

| Model | Tier |
|---|---|
| GPT-3.5 Turbo | ⚡ fast |
| GPT-4o Mini | ⚡ fast |
| GPT-4o | 💪 power |
| GPT OSS 20B | 🆓 free |
| GPT OSS 120B | 🆓 free |

</details>

<details>
<summary><b>Meta</b></summary>

| Model | Tier |
|---|---|
| Llama 3.2 3B | 🆓 free |
| Llama 3.1 70B | 🧠 smart |
| Llama 3.3 70B | 🆓 free |

</details>

<details>
<summary><b>Mistral</b></summary>

| Model | Tier |
|---|---|
| Mistral Small 3.1 | 🆓 free |
| Mixtral 8x7B | 🧠 smart |
| Dolphin Mistral 24B | 🆓 free |

</details>

<details>
<summary><b>DeepSeek</b></summary>

| Model | Tier |
|---|---|
| DeepSeek Chat V3 | 🧠 smart |
| DeepSeek R1 | 🆓 free |

</details>

<details>
<summary><b>Qwen</b></summary>

| Model | Tier |
|---|---|
| Qwen3 Coder 480B | 🆓 free |
| Qwen3 Next 80B | 🆓 free |

</details>

<details>
<summary><b>NVIDIA</b></summary>

| Model | Tier |
|---|---|
| Nemotron Super 120B | 🆓 free |
| Nemotron Nano 30B | 🆓 free |
| Nemotron Omni 30B | 🆓 free |
| Nemotron Nano 12B VL | 🆓 free |
| Nemotron Nano 9B | 🆓 free |

</details>

<details>
<summary><b>Nous Research</b></summary>

| Model | Tier |
|---|---|
| Hermes 3 405B | 🆓 free |

</details>

<details>
<summary><b>MiniMax</b></summary>

| Model | Tier |
|---|---|
| MiniMax M2.5 | 🆓 free |

</details>

<details>
<summary><b>Z.ai</b></summary>

| Model | Tier |
|---|---|
| GLM 4.5 Air | 🆓 free |

</details>

<details>
<summary><b>Tencent</b></summary>

| Model | Tier |
|---|---|
| Hunyuan 3 Preview | 🆓 free |

</details>

<details>
<summary><b>LiquidAI</b></summary>

| Model | Tier |
|---|---|
| LFM 2.5 1.2B | 🆓 free |
| LFM 2.5 1.2B Thinking | 🆓 free |

</details>

<details>
<summary><b>Poolside</b></summary>

| Model | Tier |
|---|---|
| Laguna M.1 | 🆓 free |
| Laguna XS.2 | 🆓 free |

</details>

<details>
<summary><b>OpenRouter (Fallback)</b></summary>

| Model | Tier |
|---|---|
| OR Auto (Free) | 🆓 free |

</details>

---

## 🔑 Configuration

Before running, add your API keys near the top of `Monitor_X.py`:

```python
VT_API_KEY         = "your_virustotal_api_key_here"
OPENROUTER_API_KEY = "your_openrouter_api_key_here"
```

| Key | Used For | Get a Key |
|---|---|---|
| `VT_API_KEY` | File/URL scanning via VirusTotal | [virustotal.com](https://www.virustotal.com/) |
| `OPENROUTER_API_KEY` | Powers all AI analysis + chat features | [openrouter.ai](https://openrouter.ai/) |

You can also select which AI model powers each feature independently:

```python
OPENROUTER_MODEL   = "google/gemini-flash-1.5"   # Auto-scan AI (Settings tab)
CHAT_MODEL         = "google/gemini-flash-1.5"   # Chatbot
AI_REPORT_MODEL    = "google/gemini-flash-1.5"   # AI Reports tab
```

> 💡 The app runs without API keys, but AI-based flagging, chat, and VirusTotal scans will be disabled or limited until keys are provided.

---

## 🚀 Usage

1. Launch `Monitor_X.py` — ideally **"Run as Administrator"** for full access to registry and process management.
2. Use the top tab bar to navigate between Processes, Network, Startup, AI Reports, Alerts, VirusTotal, System, Settings, Kernel, DL Guard, and Report.
3. Open the floating chat bubble anytime to ask the AI assistant about anything currently on your screen — flagged processes, open connections, recent alerts, etc.
4. Review the **Alerts** tab for a consolidated view of everything flagged as suspicious.

---

## 🧰 Tech Stack

- **GUI Framework:** PyQt5 (+ optional PyQtChart for charts)
- **System Introspection:** psutil, winreg, ctypes, subprocess, socket
- **AI Layer:** OpenRouter API (via `requests`)
- **Threat Intelligence:** VirusTotal API v3

---

## ⚠️ Disclaimer

Monitor-X requires elevated (Administrator) privileges to inspect and, where necessary, terminate processes or modify startup/registry entries. Use it only on systems you own or are authorized to monitor. AI-generated risk assessments are advisory — always verify critical findings (e.g., via VirusTotal or manual investigation) before taking destructive action such as killing a process or deleting a file.

---

## 📄 License

Proprietary — © D4RK TIG3R. All rights reserved unless otherwise licensed.

---

<div align="center">

**D4RK TIG3R**

</div>
