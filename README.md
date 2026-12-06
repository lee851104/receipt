**English** | [繁體中文](README.zh-TW.md)

# You Are What You Buy.

**Upload e-invoice records to let AI decode your lifestyle taste — and match with people who share similar or complementary habits.**

[![CI](https://github.com/lee851104/receipt/actions/workflows/ci.yml/badge.svg)](https://github.com/lee851104/receipt/actions/workflows/ci.yml)

## 1. Problem Statement

| Everyday Friction | How This Project Solves It |
|---|---|
| Manual expense tracking is tedious and hard to sustain | Directly imports Taiwan Ministry of Finance e-invoice CSV files — zero manual entry |
| Raw receipt line items don't reveal lifestyle habits | AI classifies every item into 10 categories and generates a monthly spending recap |
| Social/dating profiles are easy to embellish | Derives an 18-dimension "taste profile" from real spending to match similar or complementary people |

People rarely keep buying things they dislike just to look good — making everyday spending an honest reflection of lifestyle taste.

**👉 [Interactive Online Demo (No Install Required)](https://lee851104.github.io/receipt/demo/):** Pick a fictional demo account to explore monthly spending recaps, match lists, and taste connection graphs. This is a pre-computed static showcase; for full upload and registration features, run locally via [Quick Start](#6-quick-start).

## 2. Interface Walkthrough

![UI Demo: Home, monthly spending recap, similar match list, and taste connection graphs (+95% similar vs. -51% complementary)](docs/assets/readme-demo.gif)

The demo sequence shows:
1. **Home:** Choose between inspecting your own taste profile or matching with others.
2. **Monthly Recap:** Spending breakdown by item, active spending days, and category shares.
3. **Match List:** Top-5 most similar matches, with toggles for "Complementary" matches or filtering by district/city.
4. **Taste Connection Graph (Similar +95%):** Side-by-side comparison across 18 traits; green lines highlight shared habits.
5. **Taste Connection Graph (Complementary −51%):** Dashed orange lines highlight contrasting habits (e.g., dining out vs. home cooking).

All users, merchants, and transactions shown are fictional demo data. For the full upload, scoring breakdown, and settings walkthrough, see the [9-Scene UI Tour](docs/assets/v2-contract-demo.gif).

## 3. Tech Stack & Rationale

| Component | Technology | Rationale |
|---|---|---|
| **Backend** | Python, FastAPI | Clean syntax with auto-generated OpenAPI docs for smooth frontend/backend collaboration |
| **Database** | SQLite | Single-file database requiring zero external server setup |
| **Item Classification (10 classes)** | Fine-tuned Chinese BERT | Receipt item names are short and heavily abbreviated; selected after benchmarking against two lighter baselines |
| **Item Attributes (16 traits, e.g., sugary, bulk-buy)** | Local `Qwen3-4B` via `llama.cpp` | Runs locally so real purchase records never leave the machine; benchmarked against 8B and found faster with higher accuracy |
| **Matching Engine** | Weighted Cosine Similarity | Decomposable per trait so the UI can explain *exactly why* two people matched |
| **Authentication** | JWT, Argon2 | Industry-standard stateless tokens and password hashing |
| **Frontend** | Vanilla HTML, CSS, JavaScript, SVG | Framework-free, served directly by FastAPI as a single deployable service |
| **Deployment** | Docker Compose | One command to launch — reviewers don't need to configure Python |
| **CI** | GitHub Actions | Automatically runs tests and builds/verifies Docker images on every push |

**Why BERT?** Benchmarked against two lighter classifiers on real receipt items — BERT achieved the highest accuracy at the trade-off of higher latency and footprint:

![Comparison of 3 item classifiers: TF-IDF + Logistic Regression (6/7, 0.01s/1k, 0.7 MB, 125 MB RAM), Embedding + Logistic Regression (5/7, 2.7s/1k, 96 MB, 450 MB RAM), and BERT (7/7, 16.6s/1k, 410 MB, 1,153 MB RAM)](docs/assets/model-comparison.png)

**Vector Storage:** Each user's 18-dimension taste vector is stored as a single row in SQLite's `profiles` table and scored in Python during matching.

## 4. Architecture

```mermaid
flowchart LR
    U["User Uploads<br/>E-Invoice CSV"] --> API["FastAPI Backend"]
    API --> C["① Item Classification<br/>BERT: 10 Categories"]
    C --> A["② Item Attributes<br/>Qwen3-4B: 16 Traits"]
    A --> V["③ Taste Vector<br/>18-Dim Profile"]
    V --> DB[("SQLite")]
    DB --> M["④ Matching<br/>Top-5 Similar / Complementary"]
    M --> W["Web UI: Recap, Graph & Score Breakdown"]
```

1. **Upload:** Parses monthly e-invoice CSVs, filtering out voided receipts and sub-NT$10 line items (such as discounts).
2. **Classification:** BERT assigns each item to 10 categories (meals, drinks, snacks, etc.), flagging low-confidence items as pending review.
3. **Attribute Extraction:** Local Qwen evaluates 16 behavioral traits (e.g., sugary, bulk-buying). Results are cached per unique item name so each item is only queried once.
4. **Taste Vector:** Aggregates spending into 18 bipolar lifestyle scores (e.g., *Frugal ↔ Indulgent*, *Dining Out ↔ Home Cooking*).
5. **Matching:** Compares against other users; scores ≥ +30% appear as **Similar**, and ≤ −10% appear as **Complementary**.

Classification and attribute extraction run asynchronously in the background with live progress updates in the UI.

## 5. Engineering Highlights

| Highlight | Implementation |
|---|---|
| **Explainable Matching** | Cosine similarity is decomposed across all 18 traits; the breakdown panel shows exact per-trait contributions summing to the total score |
| **Similar & Complementary Discovery** | Negative similarity captures opposite habits and surfaces them in a dedicated "Complementary" tab |
| **Privacy First** | Real receipts are excluded from Git and never sent to cloud LLMs; location identifiers are stripped before matching |
| **Runs Without a GPU** | Supports mock classifiers and cached attribute lookups so the full service runs smoothly on CPU-only machines |
| **Transparent Evaluation** | BERT scored **42/50 (84%)** on held-out real receipt items; evaluation reports explicitly disclose small-sample limitations |
| **Comprehensive Testing** | **570 Python tests + ~150 frontend tests** executed automatically on every push |

## 6. Quick Start

### Option 1: Docker (Recommended)

Install and start [Docker Desktop](https://www.docker.com/products/docker-desktop/), then run:

```bash
git clone https://github.com/lee851104/receipt.git
cd receipt
docker compose up --build -d
```

Initial image build takes a few minutes (~1.7 GB). Once running, open:
- Web UI: <http://127.0.0.1:8000/web/> (pick any demo account to log in)
- API Docs: <http://127.0.0.1:8000/docs>

Stop the service with `docker compose down`.

### Option 2: Windows + Python 3.12

```powershell
py -3.12 -m venv .venv
.venv/Scripts/python.exe -m pip install -r requirements.txt
```

Double-click `start.bat` to launch the backend and open the web UI automatically.

Both options default to a mock classifier and 300 pre-seeded fictional accounts (no GPU or model downloads required). To test receipt uploads, generate a synthetic CSV with `.venv/Scripts/python.exe -m scripts.make_demo_upload --month 2026-06`. See [Setup Details](docs/setup.md) to enable real BERT and local Qwen inference.

## 7. Further Reading

- [Matching Formula Walkthrough](docs/team/concepts.md): Step-by-step calculation reaching +82% using two fictional users
- [Setup & Configuration Details](docs/setup.md): Docker, model configuration, testing, and demo recording
- [Team Overview & API Spec](docs/team/overview.md): Role split, decision log, and all 17 API endpoints
- [System Design Decisions](openspec/changes/archive/2026-10-19-add-matching-system/design.md): Trade-offs behind each technical choice
- Evaluation Reports: [Item Classification](docs/results/classification-real25-holdout.md), [Item Attributes](docs/results/attributes.md), [Matching Validation](docs/results/matching.md)
- [v1 Static Prototype](docs/v1-prototype.md): Serverless single-file version ([open online](https://lee851104.github.io/receipt/invoice-insights.html))

## 8. License

Code is licensed under the [MIT License](LICENSE). All demo data is fictional; real receipts, real item strings, and model weights are excluded from this repository and its license.
