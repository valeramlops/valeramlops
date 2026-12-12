### Hi, I'm Valeriy Vorobev 👋

**ML / MLOps Engineer** focused on production Computer Vision, LLM agents, and reliable Python infrastructure.

---

### Commercial Experience (NDA)

* **ML / Computer Vision Engineer — Applied Technologies**
  * **Industrial Safety CV (UAE Commercial Contract):** Worked on training and fine-tuning RF-DETR models. Also built and optimized a PPE detection & tracking pipeline (`YOLO11`, `RF-DETR Small`, `ByteTrack`) with automated dataset cleaning and FP32 `ONNX` export (`512×512`). Deployed **unchanged into a commercial production contract in the UAE**.
  * **AI Agents & RAG:** Architecting an e-commerce AI assistant with hybrid search (`PostgreSQL` + `pgvector` + `tsvector` + RRF), read-only DB isolation, deterministic business logic, and automated evals (`Tool Accuracy`, `Faithfulness`, cost/latency tracking).

* **Computer Vision Engineer — Video Forensics & Enhancement System (B2B Contract, NDA)**
  * Developed an interactive `Python` / `PyTorch (CUDA)` tool for enhancing low-quality surveillance footage.
  * Implemented interactive ROI selection (selecting a target object or person directly on a video frame), combining mathematical image processing with AI-based upscaling and facial/detail restoration (`OpenCV`, `ControlNet`, `CodeFormer`), multi-stage enhancement presets, and export of processed frames.

---

### Core Tech Stack
* **ML / CV / LLM:** Python, PyTorch, CUDA, OpenCV, ONNX / ONNX Runtime, OpenVINO, RF-DETR, YOLO11, ByteTrack, ControlNet, CodeFormer, Pydantic AI, RAG, Embeddings (`bge-m3`, `Qwen3-Embedding`)
* **Backend & Data:** FastAPI, Pydantic v2, SQLAlchemy 2.0 (async), PostgreSQL, pgvector, Redis, Celery, MinIO S3
* **MLOps & Infra:** Docker, Docker Compose, Prometheus, Grafana, NVIDIA DCGM Exporter, GitHub Actions, pytest, uv

---

### Projects
* **[PipeSim](https://github.com/valeramlops/PipeSim)** — MLOps pipeline simulator platform with FastAPI, PostgreSQL, Celery, Docker Compose, CI/CD, Prometheus, Grafana, and NVIDIA DCGM monitoring.
* **[AI Shop Assistant](https://github.com/valeramlops/shop-ai-assistant)** *(In Progress)* — LLM agent with hybrid PostgreSQL search (`pgvector` + `tsvector`), tool calling, and automated quality/cost evals.
* **[WIP] [HydraQ_Alpha](https://github.com/valeramlops/HydraQ_Alpha)** *(In Progress)* — Early-stage QMLOps research prototype for chaotic dynamics modeling via Quantum Reservoir Computing (`PyTorch complex64`, FastAPI, Celery, MinIO S3).

---

### Contacts
* **Telegram:** [@jolichaos](https://t.me/jolichaos)
* **Email:** vorobevpp24@gmail.com
