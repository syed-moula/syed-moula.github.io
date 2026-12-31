---
title: Syed Moula
---

# Syed Moula: AI Engineer

Bengaluru, India · [LinkedIn](https://linkedin.com/in/syed-moula) · [Email](mailto:syedmoula096@gmail.com)

I build and run production machine-learning systems, with 8+ years across computer vision, document intelligence and LLM agents. My work covers architecture, data pipelines, training, evaluation and deployment on AWS, GCP and on-prem.

## Projects

| Project | Area | When |
|---|---|---|
| [Blood Intel](#blood-intel) | LLM agents, clinical documents | 2025–2026 |
| [Ask Loop](#ask-loop) | LLM agents, HR assistant | 2026 |
| [UrbanAI](#urbanai) | Video analytics | 2024–2025 |
| [OnArrival](#onarrival) | Document intelligence | 2023–2024 |
| [Operator Guidance System](#operator-guidance-system) | On-prem manufacturing software | 2022–2023 |
| [LIMS](#lims) | Lab management platform | 2021–2022 |
| [AI Physio](#ai-physio) | Pose estimation | 2020 |
| [Smart Scanner](#smart-scanner) | On-device OCR | 2019–2020 |
| [Automated Portfolio Tool](#automated-portfolio-tool) | Trading automation | 2018–2019 |

---

## Blood Intel

**Agentic diagnostic assistant** · AI Engineer, Loop Health · Jul 2025 – May 2026

**Problem.** Turn lab report PDFs into cited findings that a user can ask follow-up questions about.

**What it does.** Extracts biomarkers, runs GP triage and specialist findings, attaches citations and supports multi-turn follow-up.

**Flow:** `Lab PDF → biomarker extraction → GP triage → specialist findings → cited answer → follow-up`

**My work**
- Owned the design and the production path: hybrid rule-based and LLM extraction, Temporal orchestration, WebSocket progress, multi-LLM routing and versioned prompts in LangSmith.
- Moved the product from a LangChain / Streamlit prototype to a GKE service behind Kong, including HTTPS and multi-cluster networking.
- Built the knowledge layer: ingestion of 4,500+ papers, BioPortal and SNOMED/UMLS normalisation, and an MCP tool server so agents query Neo4j, Firestore and Postgres without holding database credentials.
- Grounded answers in a Neo4j knowledge graph, with an evaluation harness for accuracy, completeness and latency.

**Result.** Lab report extraction takes about 20–25 seconds for 15–20 page PDFs.

**Stack:** Python, LangChain, Temporal, LangSmith, Neo4j, Firestore, Postgres, MCP, GKE, Kong

## Ask Loop

**HR dashboard assistant** · AI Engineer, Loop Health · May – Jun 2026

**Problem.** Answer questions on policies, employees, claims, enrolments and CD accounts, without exposing one employer's data to another.

**Flow:** `Question → triage → tool-calling loop → backend APIs → streamed answer`

**My work**
- Shipped the agentic flow: query triage, tool-calling loop, backend APIs and SSE streaming.
- Added module-level access control, conversation-ownership checks and cross-company gates.
- Added signed URLs for e-cards, and integrated the TypeScript backend with the React dashboard.

**Result.** Latency and answer quality improved after each production release, tracked through Langfuse traces.

**Stack:** TypeScript, Hono, React, SSE, Langfuse

## UrbanAI

**Road-safety video analytics** · Lead Engineer, Scientist Technologies · May 2024 – Mar 2025 · [geturbanai.com](https://geturbanai.com)

**Problem.** Audit road safety from hundreds of hours of traffic video.

**Flow:** `Video → Kafka / S3 → detection and tracking on EC2 workers → safety metrics → Superset dashboards`

**My work**
- Designed the core application architecture and took part in roadmap discussions with the founding team.
- Built the data pipeline on Kafka, S3 and Postgres, with Faster R-CNN, YOLO and a multi-object tracker in PyTorch.
- Developed multi-server inference with the AWS CLI and boto3 so several EC2 workers process video at once.
- Implemented safety metrics (conflicts, speeds, timings, road-user behaviour) and Superset dashboards.

**Stack:** PyTorch, YOLO, Faster R-CNN, Kafka, AWS, Postgres, Pandas, scikit-learn, NumPy, Apache Superset

## OnArrival

**Visa document automation** · Lead Engineer, Scientist Technologies · May 2023 – Apr 2024

**Problem.** Classify, extract and parse visa application documents.

**Flow:** `Document → classification → extraction → parsing`, each a separate service on GCP

**My work**
- Built a Streamlit prototype, then designed the architecture and the production Flask backend with PaddleOCR.
- Classified 17 document types using YOLO on images and text similarity on OCR output.
- Extracted data from 15 document types using NER with BERT-mini.
- Deployed multiple services on one GCP server to reduce cost and idle time.

**Results.** Over 95% accuracy on Indian passport fields; about 1,000–1,500 passport images processed per day.

**Stack:** Python, Flask, PaddleOCR, YOLO, BERT-mini, Streamlit, GCP

## Operator Guidance System

**Assembly-line guidance for Mersen** · Lead Engineer, Scientist Technologies · May 2022 – Apr 2023

**Problem.** Guide operators through complex electrical-equipment assembly, reduce errors and track work orders, entirely on-prem.

**My work**
- Wrote the technical proposal and designed the application architecture.
- Implemented the Flask backend, with MongoDB for documents and Postgres for application data.
- Built a licence and access-control service using PyCryptodome and asymmetric cryptography.
- Set up remote access for deployment and monitoring after installation.

**Stack:** Flask, MongoDB, Postgres, PyCryptodome, Linux

## LIMS

**Laboratory information management for construction labs** · Senior Engineer, Scientist Technologies · Jan 2021 – Apr 2022

**Problem.** Manage lab work from test request through result verification to report download.

**My work**
- Designed and implemented the Flask backend, with a relational database on GCP.
- Built statistical control-chart dashboards in Streamlit on SQL Server.
- Added digital signatures to keep reports tamper-evident.
- Implemented two React frontend modules.

**Scale.** 50+ test types, 200+ tests per week, concurrent use across 7 labs.

**Stack:** Flask, React, Streamlit, SQL Server, GCP

## AI Physio

**Physiotherapy session analysis** · Senior Engineer, DayToDay Health project · Apr – Dec 2020

**Problem.** Track physiotherapy sessions from video and produce progress reports for physiotherapists.

**Flow:** `Session video → BlazePose keypoints → posture classification → progress report`

**My work**
- Proposed technical solutions, including competitor research.
- Implemented 33-keypoint tracking with BlazePose and benchmarked alternative pose networks.
- Trained a custom posture classifier.
- Built asynchronous processing for concurrent requests and multiple session videos, deployed on AWS EC2.

**Stack:** BlazePose, Python, AWS EC2

## Smart Scanner

**Medical device reader** · AI Engineer, Nureca project · Apr 2019 – Mar 2020

**Problem.** Read blood-pressure and glucose meters through a phone camera, with no device connection and no internet. Generic document OCR failed on these displays.

**My work**
- Built a two-stage digit OCR network in PyTorch, trained on a few hundred images.
- Compressed GPU models to run on CPU servers without losing accuracy.
- Used TensorFlow Lite for on-device inference, including in airplane mode.

**Stack:** PyTorch, TensorFlow Lite, AWS EC2

## Automated Portfolio Tool

**Stock selection and order placement** · Application Engineer, Inuvest project · May 2018 – Mar 2019

**Problem.** Select stocks and place orders from historical performance and live market data.

**Flow:** `Zerodha API → historical ETL and live websocket stream → indicators and sentiment → scheduled and event-based orders`

**My work**
- Designed the initial architecture and shipped the product in Django.
- Built ETL with Pandas, a live streaming pipeline and Celery scheduling.
- Implemented 20+ technical indicators with TA-Lib, plus sentiment analysis on scraped market text.

**Stack:** Django, Pandas, Celery, TA-Lib, WebSocket, DigitalOcean
