# ClaimShield AI - Project Context & Blueprint

## Project Overview
**Title:** AI-based Fake Insurance Claim Detection Using Image Verification.
**Problem:** Insurance companies face fraudulent claims with AI-generated or manipulated vehicle damage images.
**Solution (ClaimShield):** A 3-layer AI-powered fraud detection system that analyzes image metadata, forensic pixel anomalies (ELA), and physical vehicle context (YOLO/OCR) to generate a real-time Fraud Risk Score (0-100%).

## Core Architecture
- **SDLC:** Incremental Model (Iterative/Lean). Chosen for safety (always having a working prototype) and parallel team development.
- **Frontend:** Responsive Web App (React 18 / Tailwind CSS). One codebase covering both mobile claimants and desktop insurance adjusters.
- **Backend:** FastAPI (Python), RESTful API, Pydantic validation.
- **Database:** PostgreSQL (Relational logic fits claim data perfectly).
- **Storage:** Local filesystem for image blob storage.

## The 3-Layer Verification Pipeline
1.  **Metadata Sentinel (Rule-based):** Uses `piexif` to extract EXIF data. Checks for timestamp mismatches vs. claim date, GPS coordinates, and traces of editing software (e.g., Photoshop).
2.  **Image Forensics (Math-based):** Error Level Analysis (ELA) using `OpenCV`. Identifies tampered regions by measuring compression level variance mathematically.
3.  **Computer Vision (AI Models):**
    - `YOLOv8`: Localizes the vehicle and detects physical damage/anomalies (texture variance).
    - `EasyOCR`: Extracts license plates to verify vehicle identity.
    - Pre-trained anomaly classifiers (`ai_classifier.pt` and `trained.pt`) integrate natively to detect AI generation (DALL-E, GANs) and specific damage types.

## Fraud Scoring Logic (Risk Triage)
- **0 - 30% (Low Risk):** Safe. Accounts for natural "technical noise" (e.g., WhatsApp compression). Claim is processed.
- **30 - 60% (Medium Risk):** Discrepancy found. Flagged for human review.
- **60%+ (High Risk):** Actionable Intelligence. Multiple independent signals (e.g., mismatched GPS *and* ELA anomalies) failed. Statistically significant proof of fraud.

## Current Implementation State
- Started setting up a Monorepo structure (`/backend`, `/frontend`, `/srs_text`).
- FastAPI `main.py` created with basic `/upload` endpoint.
- **Metadata logic** (piexif checking) is written and integrated into the `main.py` scoring logic.
- We have the two PyTorch models ready: `ai_classifier.pt` and `trained.pt`.
- *Note:* Was in the middle of installing a virtual environment (`python3.12-venv`) and downloading PyTorch dependencies to probe these two custom models for input/output shapes.

## UML Diagram Logic Built So Far
- **Use Case:** Clear paths for 'Claimant' (upload, track) vs. 'Insurance Officer' (dashboard, analytics, PDFs).
- **Class Diagram:** Inheriting `User`. `Claim` mapped 1-to-1 with `MetadataReport` and `FraudReport`. Cardinality cleanly established for PostgreSQL joins.
- **Object Diagram:** Ran a real-world snapshot (User 'Sujal' -> Claim -> Flagged 'High Risk' for Photoshop).
- **Architecture (Pipeline):** Client -> API Gateway -> Analysis Orchestrator -> Parallel AI Pipeline (Forensics & Vision) -> Scoring Engine -> DB.
- **Communication:** Numbered sequence showing API Gateway acting as the central traffic controller between Frontend, DB, and AI.

## Next Steps on the New Machine
1.  Set up the Python `venv` and `pip install -r requirements.txt`. (Requires `torch`, `ultralytics`, `fastapi`, `opencv-python-headless`, etc.)
2.  Write a simple script to load and inspect `ai_classifier.pt` and `trained.pt` to understand their input tensors and output labels.
3.  Integrate those pre-trained models into the FastAPI backend alongside the existing EXIF logic.
4.  Build the Frontend Dashboard with a 'Risk Meter' and 'Heatmap' display for the final demo.
