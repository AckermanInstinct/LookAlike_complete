# LookAlike — Unified Multimodal Phishing & Brand Spoofing SOC Engine

A complete, privacy-preserving multimodal phishing detection platform integrating:

1. **SOC Dashboard Frontend (`frontend/`)**: Interactive Threat Scanner (URL, Email/.EML, Screenshot & OCR modes), Overview, NLP Evidence Analysis, Brand Intelligence, Credential Detection, Threat Intelligence (IOC + STIX 2.1), Model Performance, Scan History, and Settings.
2. **FastAPI + Async SQLite Backend (`app/`)**:
   - **Email Forensics (`app/services/email_forensics.py`)**: RFC 5322 `.eml` parsing, display-name spoofing, `Reply-To` / `Return-Path` mismatch, `Received` routing hops, anchor-to-`href` mismatch, and out-of-scope executable attachment flagging.
   - **SPF / DKIM / DMARC & DNS Verifier (`app/services/auth_dns.py`)**: Evaluates `Authentication-Results` and `Received-SPF`, bounded async DNS TXT lookups, explicit `Undefined` tracking.
   - **Domain & Email-to-URL Analyzer (`app/services/domain_analyzer.py`)**: Offline-safe `tldextract`, Damerau-Levenshtein & combosquatting detection, Unicode homoglyphs & Punycode (`xn--`), subdomain entropy.
   - **NLP Phishing Classifier (`app/services/nlp_engine.py` + `nlp/`)**: Fine-tuned **DistilBERT** (`wizm0hit/lookalike-distilbert-phishing`, cached locally in `models/distilbert_phishing/`) with overlapping 384-token chunking, `EmailEvidenceDetector`, and calibrated 4-vector fallback (`urgency`, `coercion`, `credential_prompt`, `financial_prompt`).
   - **Web Sandbox & Credential-Flow Inspector (`app/services/web_sandbox.py`)**: SSRF-protected HTML/Playwright capture + DOM `<form action>` cross-domain exfiltration detection.
   - **Computer Vision Engine (`app/services/vision_engine.py` + `vision/`)**: **YOLO11n Form Detector** (`vision/form_detection_model/best.pt`), **RTMDet-M 609-Class Brand Logo Detector** (`wizm0hit/lookalike-vision-models` -> `models/vision/RTMDet_best.pth`), brand palette matching, and annotated bounding-box screenshot overlays.
   - **Multimodal Threat Fusion (`app/services/threat_fusion.py`)**: `0–100` threat scoring, cross-modal corroboration bonus, radar metrics, and Evidence Confidence Boundary.
   - **Local Attack Story & Evidence Graph (`app/services/slm_story.py`)**: 7-stage Attack Story + Evidence Graph with local-only Ollama SLM support and deterministic grounded fallback.
   - **SQLite Persistence (`app/db/`)**: Stores `investigations`, `analyst_feedback_logs`, `domain_policies` (Quarantined / Whitelisted / False Positive), and `system_settings`.

## Quickstart

```powershell
cd LookAlike
pip install -r requirements.txt
python run.py
```

Then open **http://127.0.0.1:8000** in your browser (Swagger API docs at **http://127.0.0.1:8000/docs**).

## Run Tests

```powershell
cd LookAlike
python -m pytest -v
```
