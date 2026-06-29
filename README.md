# SMAIBY OTA AI Models

Repository for AI model releases used by the **SMAIBY** smart baby safety system.

This repository hosts versioned AI models and update manifests that can be downloaded by SMAIBY devices or by the SMAIBY Web Updater.

---

## Overview

SMAIBY uses a **Seeed Grove Vision AI V2** module to perform onboard AI inference.

The AI model is continuously improved and can be updated independently from the ESP32 firmware.

This repository contains:

* AI model binaries
* Update manifests
* Release information
* Version history

---

## Repository Structure

```
/
├── manifest.json
├── models/
│   ├── smaiby_model_v1.0.0.bin
│   ├── smaiby_model_v1.0.1.bin
│   └── ...
└── README.md
```

---

## Update Process

The update workflow is designed as follows:

```
Edge Impulse
        │
        ▼
Model Training
        │
        ▼
Deploy Binary (.bin)
        │
        ▼
GitHub Repository
        │
        ▼
SMAIBY Web Updater
        │
        ▼
Seeed Grove Vision AI V2
```

---

## Manifest Format

Example:

https://raw.githubusercontent.com/SMAIBY/smaiby-ota/refs/heads/main/model-manifest.json

```json
{
    "version": "1.0.1",
    "url": "https://raw.githubusercontent.com/<USER>/smaiby-ota/main/models/smaiby_model_v1.0.1.bin",
    "size": 734512,
    "sha256": "<SHA256>"
}
```

---

## Versioning

Model versions follow Semantic Versioning.

Example:

```
1.0.0
1.0.1
1.1.0
2.0.0
```

---

## Integrity Verification

Before flashing a model, the updater should verify:

* file size
* SHA256 checksum
* model version
* compatibility with the installed firmware

Only verified models should be installed.

## Generating the SHA256 Checksum (Windows)

Before publishing a new AI model, calculate its SHA256 checksum and add it to the `manifest.json` file.

### Using Windows PowerShell

Open a PowerShell window in the directory containing the model file and execute:

```powershell
Get-FileHash .\smaiby_model_v1.0.1.bin -Algorithm SHA256
```

Example output:

```text
Algorithm       Hash                                                                   Path
---------       ----                                                                   ----
SHA256          8F3B47A5D3A9F5D9A0D6D0A2D1F54C9B1A6F7F87F5F34B0F1E6D4A3A1E7C9A1B       C:\Models\smaiby_model_v1.0.1.bin
```

Copy the value from the **Hash** column into the `manifest.json` file:

```json
{
    "version": "1.0.1",
    "url": "https://raw.githubusercontent.com/<USER>/smaiby-ota/main/models/smaiby_model_v1.0.1.bin",
    "size": 734512,
    "sha256": "8F3B47A5D3A9F5D9A0D6D0A2D1F54C9B1A6F7F87F5F34B0F1E6D4A3A1E7C9A1B"
}
```

### Using the Windows Command Prompt

Alternatively, open a Command Prompt and run:

```cmd
certutil -hashfile smaiby_model_v1.0.1.bin SHA256
```

Example output:

```text
SHA256 hash of smaiby_model_v1.0.1.bin:
8f3b47a5d3a9f5d9a0d6d0a2d1f54c9b1a6f7f87f5f34b0f1e6d4a3a1e7c9a1b

CertUtil: -hashfile command completed successfully.
```

The checksum should always be recalculated after every model rebuild, even if the filename remains unchanged.


---

## Supported Hardware

* Seeed Grove Vision AI V2
* ESP32-S3
* SMAIBY Smart Baby Safety System

---

## Future Roadmap

Planned features include:

* OTA AI model updates over Wi-Fi
* USB Web Updater
* Android Companion App
* Automatic update notifications
* Secure model signing
* Rollback support

---

## License

Copyright © SMAIBY

All rights reserved.
AI models and binaries are proprietary and intended exclusively for SMAIBY products.
