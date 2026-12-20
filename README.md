# Aura: privacy-preserving medical image analysis on Cardano

**🏆 National Winner, Cardano Hackathon Asia (prize: ₹2,00,000)**

Aura is a hackathon prototype that segments suspicious regions in a medical image with MedSAM, shows where the model looked, and demonstrates how payment and privacy could work on Cardano and Midnight.

> ⚠️ A research prototype, not a medical device. Do not use it for diagnosis.

## Contents

- [The problem](#the-problem)
- [What works and what is simulated](#what-works-and-what-is-simulated)
- [Architecture](#architecture)
- [Workflows](#workflows)
- [AI pipeline](#ai-pipeline)
- [Frontend](#frontend)
- [API](#api)
- [Tech stack](#tech-stack)
- [Repository layout](#repository-layout)
- [Run it](#run-it)
- [Planned design](#planned-design)
- [Limitations](#limitations)
- [Roadmap](#roadmap)

## The problem

| Problem | Why it matters | Aura's idea |
|---|---|---|
| Medical images are sensitive | AI services ask you to hand them over and trust the server | Publish a proof about the result, not the image or diagnosis |
| Payment comes before proof of service | A patient can't tell whether the analysis ran | Escrow that pays out only after verification |
| A model's output is hard to check | A label alone gives a doctor nothing to inspect | Show the mask, heatmap and region scores |

## What works and what is simulated

| Part | State |
|---|---|
| Web dashboard (Next.js) | ✅ Working |
| Upload → FastAPI backend → results view | ✅ Working |
| MedSAM (ViT-B) segmentation | ✅ Working, needs the checkpoint file |
| Heatmap and region scores | ✅ Working |
| Diagnosis label and confidence | ⚠️ Demo rule with fixed values, not a trained classifier |
| Patient list, analytics, system console | ⚠️ Sample data |
| Cardano payment | ⚠️ Simulated in the UI; no transaction is sent |
| Midnight zero-knowledge proof | ⚠️ Placeholder SHA-256 hash, not a ZK proof |
| Masumi payment check | ❌ Not implemented; the header is only logged |

## Architecture

### What runs today

```mermaid
flowchart LR
    U([User]) --> FE

    subgraph FE["Frontend (Next.js, :3000)"]
        UP[Upload zone] --> PM[Payment modal<br/>simulated] --> API[lib/api.ts]
        DV[Diagnostic detail view]
    end

    subgraph BE["Backend (FastAPI, :8000)"]
        JOB[POST /job] --> CORE[core_logic.py]
        CORE --> XAI[MedSAMExplainer]
        CORE -.no checkpoint.-> MOCK[Mock results]
        JOB --> HASH[Proof placeholder<br/>SHA-256]
    end

    MODEL[(medsam_vit_b.pth)] --> CORE
    API -- base64 image --> JOB
    JOB -- label, mask, heatmap, scores, hash --> DV
```

### Components

| Component | File | Job |
|---|---|---|
| Dashboard shell | `components/aura-dashboard.tsx` | tabs, state, the upload-to-result flow |
| Upload zone | `components/smart-upload-zone.tsx` | picks the image |
| Payment modal | `components/payment-modal.tsx` | simulated connect → pay → success |
| API client | `lib/api.ts` | base64 encoding, `POST /job`, health check |
| Result view | `components/diagnostic-detail-view.tsx` | image, mask, heatmap, scores |
| API server | `backend/ai-agent/main.py` | endpoints, image decoding, response |
| Inference | `backend/ai-agent/core_logic.py` | model loading, segmentation, label, fallbacks |
| Explainability | `utils/xai_explainability.py` | masks, heatmaps, Grad-CAM, occlusion scores |

## Workflows

### One analysis, end to end

```mermaid
sequenceDiagram
    actor U as User
    participant FE as Dashboard
    participant PM as Payment modal
    participant BE as FastAPI
    participant AI as MedSAM

    U->>FE: choose an image
    FE->>PM: open
    U->>PM: connect wallet, pay
    Note over PM: simulated with timers,<br/>nothing goes on-chain
    PM->>FE: payment complete
    FE->>BE: POST /job (image_base64, patient_id)
    BE->>AI: run_inference(image)
    AI-->>BE: mask, heatmap, region scores, label
    BE->>BE: make placeholder proof hash
    BE-->>FE: JSON result
    FE-->>U: detail view
```

### Model loading and fallbacks

```mermaid
flowchart TD
    S([Backend starts]) --> A{segment_anything importable<br/>and checkpoint present?}
    A -- no --> F[Fallback mode]
    A -- yes --> L[Load MedSAM ViT-B on CPU]
    L --> E{Explainer works?}
    E -- yes --> X[Segmentation + explanation]
    E -- no --> B[Plain SAM segmentation]
    B -- error --> F
    F --> M[Random mock regions,<br/>label ends in 'Mock']
```

The backend log says which path ran. `GET /health` reports only whether the AI modules imported, not whether the checkpoint loaded.

## AI pipeline

```mermaid
flowchart TD
    I[RGB image] --> R[Resize to 1024 x 1024, normalise]
    P[Box prompt: central half of the image] --> PE[Prompt encoder]
    R --> IE[ViT-B image encoder]
    IE --> MD[Mask decoder]
    PE --> MD
    MD --> PR[Probability map]
    PR --> MK[Mask: top 20% of probabilities]
    PR --> HM[Colour heatmap]
    MK --> RS[Region scores]
    MK --> LB[Label from mask coverage]
    K[Optional Keras mitosis model] -.Grad-CAM.-> HM
```

### Label rule

| Mask coverage | Label | Confidence shown |
|---|---|---|
| over 15% | Invasive Ductal Carcinoma | 0.958 |
| over 5% | Suspicious Mass Detected | 0.823 |
| otherwise | No Significant Abnormality | 0.712 |

This is a placeholder. Because the mask keeps the top 20% of pixels, most images will fall in the first row, so the label says nothing about the image. The confidence values are constants.

## Frontend

| Tab | Shortcut | Shows |
|---|---|---|
| Patients | `P` | patient list (sample data) |
| Diagnostics | `D` | upload workspace and patient queue |
| Analytics | `A` | charts (sample data) |
| Settings | `S` | preferences |
| About | | team page |

`T` toggles light and dark themes. The interface has strings for English, Spanish, French, German, Chinese and Japanese.

## API

Base URL: `http://127.0.0.1:8000`

| Method | Path | Returns |
|---|---|---|
| GET | `/health` | `status`, `service`, `ai_available` |
| GET | `/cost` | `amount` (10), `currency` (ADA) |
| POST | `/job` | analysis result |

**Request**

```json
{ "image_base64": "data:image/png;base64,...", "patient_id": "patient-123" }
```

**Response**

```json
{
  "diagnosis": "…",
  "confidence": 0.958,
  "original_image": "data:image/png;base64,…",
  "segmentation_mask": "data:image/png;base64,…",
  "grad_cam_heatmap": "data:image/png;base64,…",
  "shap_values": { "center": 0.4, "top": 0.1 },
  "midnight_proof_hash": "…"
}
```

`shap_values` are region scores, not true SHAP values. Use PNG or JPEG: the upload zone also offers DICOM, which the backend can't decode.

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | Next.js 16, React 19, TypeScript, Axios |
| Backend | FastAPI, Uvicorn, Pydantic |
| AI | PyTorch, Segment Anything with MedSAM weights, OpenCV, NumPy, Pillow |
| Chain layer (planned) | Cardano, Midnight, Masumi |

## Repository layout

The runnable version is in `medical-dashboard-design-2/`. The top-level `frontend/` and `backend/` are an earlier copy.

```
medical-dashboard-design-2/
├── backend/
│   ├── ai-agent/
│   │   ├── main.py
│   │   ├── core_logic.py
│   │   └── utils/
│   ├── midnight/aura.compact      # empty placeholder
│   └── docker-compose.yml         # draft, not needed to run
├── build/contract/                # compiled contract with no circuits
└── frontend/
    ├── app/
    ├── components/
    └── lib/
```

## Run it

You need Python 3.10+, Node 18.18+ or newer as required by Next.js 16, and pnpm.

**Backend**

```bash
cd medical-dashboard-design-2/backend/ai-agent
python -m venv venv && source venv/bin/activate
pip install fastapi uvicorn pydantic requests numpy opencv-python pillow torch torchvision
```

The backend imports `segment_anything`. Install it from [facebookresearch/segment-anything](https://github.com/facebookresearch/segment-anything), or copy `backend/ai-agent/segment_anything/` from the repository root.

Download `medsam_vit_b.pth` from the [MedSAM project](https://github.com/bowang-lab/MedSAM) into `models/`, then:

```bash
python main.py          # http://localhost:8000
```

**Frontend**

```bash
cd medical-dashboard-design-2/frontend
pnpm install
pnpm dev                # http://localhost:3000
```

## Planned design

None of this section is built yet.

```mermaid
sequenceDiagram
    actor P as Patient
    participant E as Cardano escrow
    participant A as AI agent (Masumi)
    participant Z as Midnight prover

    P->>E: lock the fee in ADA
    E->>A: job is funded
    A->>A: run MedSAM
    A->>Z: private: diagnosis, confidence
    Z-->>A: proof (public: model hash, time)
    A->>E: submit proof
    alt proof verifies before the deadline
        E->>A: release payment
    else
        E->>P: refund
    end
```

| Piece | Intended to prove or do |
|---|---|
| Escrow contract | hold the fee, release on a valid proof, refund on timeout |
| Zero-knowledge circuit | the stated model ran and met a confidence threshold, without revealing the diagnosis |
| Agent network | find inference agents and check payment before running |

## Limitations

- No trained classifier and no measured accuracy.
- The box prompt is fixed, so anything outside the centre is missed.
- No authentication, and CORS allows every origin. Do not expose the backend to the internet.
- No automated tests; `requirements.txt` is empty.
- No encryption or privacy guarantees for uploaded images yet.

## Roadmap

1. Let the user draw the region of interest.
2. Add a trained classifier and report measured accuracy.
3. Write the Midnight Compact circuit and replace the hash.
4. Send and verify real Cardano preprod payments, then add the escrow.
5. Add tests, pinned dependencies and real patient data handling.

## Credits

- [Segment Anything](https://github.com/facebookresearch/segment-anything), Meta AI
- [MedSAM](https://github.com/bowang-lab/MedSAM), Bo Wang Lab
