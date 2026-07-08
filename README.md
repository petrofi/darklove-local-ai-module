# Darklove Local AI Module 🧠🩺

![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?logo=c-sharp&logoColor=white)
![LM Studio](https://img.shields.io/badge/LM_Studio-Supported-blue?logo=alpinelinux&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-Supported-black?logo=ollama&logoColor=white)
![Arduino](https://img.shields.io/badge/Hardware-Arduino_AD8232-00979D?logo=arduino&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

> **A Privacy-First, Local AI-Powered Emotion Analysis Web API**  
> *Developed as part of the Microsoft Summer School Program.*

**Darklove Local AI Module** is a robust, privacy-centric .NET 10 Web API designed to analyze emotional cues in Turkish texts locally. It seamlessly integrates with open-weight models via **LM Studio** and **Ollama**, ensuring zero data leakage to cloud providers.

---

> [!WARNING]  
> **Medical Disclaimer**  
> This project is designed for educational and experimental purposes. It **does NOT** provide medical diagnoses and is **NOT** a replacement for professional psychological support. Crisis statements (e.g., severe depression, self-harm) are strictly handled by deterministic safety rules rather than the AI model, triggering immediate safe-routing to emergency services (e.g., `112`).

---

## 🏗️ System Architecture

```mermaid
graph TD
    Client[Web UI / Client App] -->|HTTP POST| API[.NET 10 Minimal API]
    Arduino[Arduino + AD8232 ECG] -->|Web Serial API| Client
    
    subgraph Privacy-First Environment
        API -->|Determine Context| Safety[Deterministic Safety Rules]
        Safety -->|Passes Safety Check| Routing[Model Router]
        
        Routing -->|Primary| LMS[LM Studio Runtime]
        Routing -->|Secondary| Ollama[Ollama Runtime]
        Routing -->|Fallback| RuleBase[Rule-Based Fallback Engine]
        
        LMS -->|JSON Schema| Validation[Schema Validation]
        Ollama -->|JSON Schema| Validation
    end
    
    Validation -->|Structured Output| API
    RuleBase --> API
```

## ✨ Enterprise-Grade Features

### 🤖 Local AI & Model Management
- **Universal Compatibility:** Plug-and-play support for local runtimes (LM Studio & Ollama) using models like Qwen, Granite, and Mistral.
- **Dynamic Model Switching:** List, select, and switch active local LLMs directly from the web dashboard.
- **Hugging Face Integration:** Initiate model downloads directly via catalog IDs or Hugging Face URLs with real-time progress tracking (speed, size, percentage).
- **Structured Outputs:** Enforces JSON Schema on model responses with strict application-side validation.

### 🛡️ Safety & Fallback Mechanisms
- **Deterministic Crisis Handling:** Bypasses the AI model when crisis keywords are detected, instantly providing safe support instructions and emergency routing.
- **Rule-Based Fallback:** Automatically degrades gracefully to an explainable, rule-based text analysis engine if the AI model is offline or unresponsive.
- **Strict Privacy:** Zero data logging. Restricts endpoints to the loopback interface, ensuring complete data sovereignty.

### 🩺 Hardware Integration (AD8232)
- **Real-Time ECG Context:** Connects to an Arduino Uno equipped with an AD8232 sensor via the Web Serial API directly from the browser.
- **Biometric Augmentation:** Calculates approximate BPM, rhythm status, and signal quality to inject physical context into the local chat model.

---

## 🚀 Getting Started

### Prerequisites
- [.NET 10 SDK](https://dotnet.microsoft.com/)
- [LM Studio](https://lmstudio.ai/) or [Ollama](https://ollama.com/) installed locally.

### Local Development Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/petrofi/darklove-local-ai-module.git
   cd darklove-local-ai-module
   ```

2. **Configure your Local AI Provider:**
   By default, the development profile attempts to auto-start LM Studio using the `lms` CLI tool.
   
   To use Ollama instead, override the environment variables:
   ```powershell
   $env:LocalModel__Provider = "ollama"
   $env:LocalModel__Endpoint = "http://localhost:11434"
   $env:LocalModel__Model = "qwen3:4b"
   ```

3. **Run the Application:**
   ```bash
   dotnet run --project src/Darklove.LocalAI
   ```
   Navigate to `http://localhost:5019` to access the interactive web demo and local model manager.

---

## 🧪 Testing & Validation
The project maintains a high standard of reliability with **46 comprehensive unit and integration tests** utilizing `xUnit` and `WebApplicationFactory`. Test coverage includes model routing, fallback execution, security triggers, Web UI integrity, ECG context injection, and HTTP behaviors.

```bash
dotnet test
```

---

<details>
<summary>🇹🇷 Türkçe Dökümantasyon (Turkish Documentation)</summary>

# Darklove Local AI Module

Darklove Local AI Module, Microsoft Yaz Okulu kapsamında geliştirilen, Türkçe metinlerde duygusal işaretleri yerel olarak analiz eden gizlilik odaklı bir .NET 10 Web API projesidir.

Uygulama, LM Studio veya Ollama üzerinden cihazda çalışan açık modelleri kullanır. Geliştirme profili LM Studio'yu otomatik başlatabilir, bilgisayardaki modelleri web ekranında listeler ve seçilen modeli analiz için yükler.

> [!WARNING]  
> Proje tıbbi teşhis koymaz ve profesyonel psikolojik desteğin yerine geçmez. Kriz ifadeleri yapay zekâ modeline bırakılmaz; deterministik güvenlik kurallarıyla ele alınır.

## Yerel Model Kullanımı
Geliştirme yapılandırması:
```json
{
  "LocalModel": {
    "Enabled": true,
    "Provider": "lmstudio",
    "Endpoint": "http://localhost:1234",
    "Model": "qwen/qwen3-vl-30b",
    "TimeoutSeconds": 300,
    "AutoStartRuntime": true
  }
}
```

## AD8232 / Arduino Kurulum Rehberi
Web arayüzünde "Kalp ritmine duyarlı yerel sohbet" bölümü, ek sunucu paketi kurmadan tarayıcının Web Serial API özelliğiyle Arduino seri portuna bağlanır. Arduino, AD8232 sensöründen gelen ham analog değeri 9600 baud üzerinden gönderir.
</details>

## 📄 License
This project is licensed under the MIT License.
