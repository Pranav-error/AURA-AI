# Aura: privacy-preserving medical image analysis on Cardano

**🏆 National Winner, Cardano Hackathon Asia (prize: ₹2,00,000)**

Aura is a hackathon prototype that segments suspicious regions in a medical image with MedSAM, explains the result visually, and sketches how payment and privacy could work on Cardano and Midnight.

> ⚠️ A research prototype, not a medical device. Do not use it for diagnosis.

## The problem

- Medical images are sensitive, but AI services usually ask you to hand them over and trust the server.
- Patients pay before they know the analysis ran.
- A model's output is hard to check without seeing where it looked.

## The idea

```
Upload scan → Pay in ADA → MedSAM segmentation + explanation → Proof of result → View in dashboard
```

## What works and what is simulated

| Part | State |
|---|---|
| Web dashboard (Next.js) | Working |
| Upload → FastAPI backend → results | Working |
| MedSAM (ViT-B) segmentation | Working, needs the checkpoint file |
| Heatmap and region importance scores | Working |
| Diagnosis label and confidence | Demo rule with fixed values, not a trained classifier |
| Cardano payment | Simulated in the UI; no transaction is sent |
| Midnight zero-knowledge proof | Placeholder: a SHA-256 hash, not a ZK proof |
| Masumi agent payment check | Not implemented; the header is only logged |

## How the analysis works

1. The image arrives at `POST /job` as base64.
2. MedSAM segments it, using a box over the central half of the image as the prompt.
3. The mask is built from the model's probability map and shown with a colour heatmap.
4. Region scores (top, middle, centre and so on) show where the mask is concentrated. If an optional Keras model is present, Grad-CAM is used for the heatmap.
5. A label is chosen from how much of the image the mask covers.

If the model or checkpoint is missing, the backend returns **mock results** so the UI can still be demonstrated. Check the backend log to see which mode is running.

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | Next.js 16, React 19, TypeScript, Axios |
| Backend | FastAPI, Uvicorn, Python |
| AI | PyTorch, Segment Anything with MedSAM weights, OpenCV, NumPy |
| Planned chain layer | Cardano, Midnight, Masumi |

## Repository layout

The runnable version is in `medical-dashboard-design-2/`.

```
medical-dashboard-design-2/
├── backend/
│   ├── ai-agent/
│   │   ├── main.py                    # API: /health, /cost, /job
│   │   ├── core_logic.py              # model loading and inference
│   │   └── utils/xai_explainability.py
│   └── midnight/                      # contract placeholder
└── frontend/                          # dashboard
```

## Run it

**Backend**

```bash
cd medical-dashboard-design-2/backend/ai-agent
python -m venv venv && source venv/bin/activate
pip install fastapi uvicorn pydantic requests numpy opencv-python pillow torch torchvision
```

The backend imports the `segment_anything` package. Install it from [facebookresearch/segment-anything](https://github.com/facebookresearch/segment-anything), or copy `backend/ai-agent/segment_anything/` from the repository root.

Download `medsam_vit_b.pth` from the [MedSAM project](https://github.com/bowang-lab/MedSAM) and put it in `models/`. Then:

```bash
python main.py        # http://localhost:8000
```

**Frontend**

```bash
cd medical-dashboard-design-2/frontend
pnpm install
pnpm dev              # http://localhost:3000
```

## API

| Method | Path | Returns |
|---|---|---|
| GET | `/health` | service status and whether the AI modules loaded |
| GET | `/cost` | price per job in ADA |
| POST | `/job` | diagnosis label, confidence, original image, mask, heatmap, region scores, proof hash |

## Next steps

- Train or plug in a real classifier and report measured accuracy.
- Let the user draw the region of interest.
- Replace the hash with a real Midnight Compact circuit.
- Send and verify real Cardano preprod payments.
- Add tests and a pinned `requirements.txt`.

## Credits

- [Segment Anything](https://github.com/facebookresearch/segment-anything), Meta AI
- [MedSAM](https://github.com/bowang-lab/MedSAM), Bo Wang Lab
