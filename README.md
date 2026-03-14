# 👁 ROPVision AI — Automated ROP Detection & Clinical Report Generation

**G.H. Raisoni College of Engineering & Management, Pune**  
Department of Information Technology | Project Review I  
Team: Ritesh Patil · Prashant Pawar · Pranit Khodke · Prathmesh Hajare

---

## System Overview

A complete fullstack AI system implementing the **exact pipeline from the project presentation**:

```
01 Fundus Image Acquisition
   ↓
02 Image Preprocessing (resize, normalize, histogram EQ, Gaussian filter, contrast enhance)
   ↓
03 ROI Extraction (automated region-of-interest isolation)
   ↓
04 VGG19 CNN Classification (16 conv layers, 3×3 filters, ReLU, Batch Norm, Transfer Learning)
   ↓
05 Grad-CAM + SHAP Explainability (pathological region heatmap + pixel-level contributions)
   ↓
06 Automated Clinical Report Generation (PDF with findings, XAI, recommendations)
```

---

## Architecture

```
rop-fullstack/
├── backend/                        Node.js + Express API
│   ├── server.js                   Main server (CORS, rate limit, morgan logging)
│   ├── routes/
│   │   ├── analyze.js              POST /api/analyze — full 6-step pipeline
│   │   ├── report.js               POST /api/report/narrative + /api/report/pdf
│   │   ├── patients.js             CRUD /api/patients
│   │   └── pipeline.js             GET /api/pipeline — workflow metadata
│   ├── services/
│   │   ├── grokService.js          Grok Vision API integration (Steps 1–6)
│   │   │                           ├── assessImagePreprocessing()  — Steps 1+2
│   │   │                           ├── classifyROPStage()          — Steps 3+4 (VGG19 sim)
│   │   │                           ├── generateExplainability()    — Step 5 (Grad-CAM+SHAP)
│   │   │                           └── generateClinicalNarrative() — Step 6
│   │   ├── pdfService.js           PDFKit professional clinical report
│   │   └── dataStore.js            JSON-based patient & examination store
│   └── middleware/
│       └── upload.js               Multer image upload handler
│
└── frontend/                       React 18 + Vite + Tailwind
    └── src/
        ├── App.jsx                 Root with sidebar navigation
        ├── pages/
        │   ├── Dashboard.jsx       Stats · stage chart · recent exams · use cases · performance
        │   ├── Analyze.jsx         Full 6-step pipeline UI with live progress tracker
        │   ├── Pipeline.jsx        VGG19 architecture · Grad-CAM · SHAP · challenges
        │   ├── Patients.jsx        NICU patient registry
        │   └── History.jsx         Examination history with detail panel + PDF download
        ├── components/
        │   ├── Sidebar.jsx         Navigation + backend health indicator
        │   └── UI.jsx              StageBadge, UrgencyBadge, StatCard, Spinner, Empty
        └── utils/
            ├── api.js              Axios API client
            └── constants.js        All ROP stage meta, recommendations, pipeline steps from PPT
```

---

## Quick Start

### Prerequisites
- Node.js 18+
- Grok API key from https://console.x.ai/

### 1. Install dependencies

```bash
# Backend
cd backend && npm install

# Frontend
cd ../frontend && npm install
```

### 2. Configure environment

```bash
cd backend
cp .env.example .env
# Edit .env — set GROK_API_KEY=xai-your-key-here
```

### 3. Start both servers (two terminals)

```bash
# Terminal 1 — Backend
cd backend
npm run dev          # nodemon, auto-reload
# or: npm start

# Terminal 2 — Frontend
cd frontend
npm run dev
```

Open **http://localhost:3000**

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET`  | `/api/health` | System health + Grok config status |
| `GET`  | `/api/pipeline` | 6-step pipeline metadata |
| `POST` | `/api/analyze` | Full pipeline: multipart image upload |
| `POST` | `/api/analyze/base64` | Full pipeline: base64 image body |
| `POST` | `/api/report/narrative` | Generate clinical text narrative |
| `POST` | `/api/report/pdf` | Stream PDF report |
| `POST` | `/api/report/pdf/:id` | PDF from saved examination |
| `GET`  | `/api/patients` | List all patients |
| `POST` | `/api/patients` | Register patient |
| `GET`  | `/api/patients/:id` | Patient + examination history |
| `PUT`  | `/api/patients/:id` | Update patient |
| `GET`  | `/api/patients/stats` | Dashboard statistics |
| `GET`  | `/api/patients/examinations/all` | All examinations |

### Analyze request (multipart/form-data)
```
fundusImage       — image file (required)
patientName       — string
patientId         — string
gestationalAge    — number (weeks)
weight            — number (grams)
postnatalAge      — number (weeks)
examDate          — YYYY-MM-DD
examiner          — string
eye               — Right | Left | Both
```

---

## AI Pipeline Details

### Grok Models Used
- **`grok-2-vision-1212`** — Image preprocessing assessment + VGG19-style classification + Grad-CAM/SHAP explainability
- **`grok-2-1212`** — Clinical narrative report generation

### VGG19 Architecture (Slide 6)
- 16 convolutional layers with 3×3 filters
- ReLU activation for non-linearity
- Batch normalisation for convergence stability
- Transfer Learning from ImageNet
- Fine-tuned for ROP stage classification

### ROP Classifications
| Stage | Description | Urgency |
|-------|-------------|---------|
| Normal | No ROP | Routine |
| Pre-Plus | Borderline vascular changes | Urgent |
| Plus Disease | Dilation + tortuosity | Emergency |
| Stage 1 | Demarcation line | Routine |
| Stage 2 | Ridge formation | Moderate |
| Stage 3 | Extraretinal fibrovascular proliferation | Urgent |
| Stage 4 | Partial retinal detachment (4A/4B) | Critical |
| Stage 5 | Total retinal detachment | Emergency |

---

## Performance Targets (Slide 9)
- **Accuracy** > 95%
- **Sensitivity** > 94%
- **Specificity** > 93%
- **AUC-ROC** > 0.97

## Key Use Cases (Slide 9)
1. NICU ROP Screening & Monitoring
2. Tele-ophthalmology & Remote Diagnostics
3. Clinical Decision Support Systems (CDSS)
4. Early Blindness Prevention Initiatives

---

## Disclaimer
This system is an AI-assisted screening tool. All findings must be reviewed and validated by a qualified ophthalmologist before clinical decisions are made.
