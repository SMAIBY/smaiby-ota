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
