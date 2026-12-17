# SecureShield

A self-hosted institutional security application built with ASP.NET Core 10, FastAPI, PostgreSQL 16, and MinIO. The browser interface is served by the C# API and has no external frontend runtime dependencies.

The application code now covers all twelve requested module areas. The full deployment is **not yet verified on this Windows machine**: WSL setup is incomplete and the Docker engine is unavailable. Native .NET tests and live local forensics checks now pass. See [operations](docs/OPERATIONS.md) for the remaining setup and validation steps.

## Run

With Docker Desktop's Linux engine working:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/Start-Platform.ps1
```

Open **http://127.0.0.1:8080**. The generated administrator email and password are in the private `.env` file. The script preserves existing secrets, migrates the schema, provisions a restricted runtime database role, verifies database constraints, and starts the services. No database migration is performed implicitly by the web API.

Student self-registration requires administrator activation. Staff, employee, HOD, and administrator accounts are provisioned through Administration. Staff and HOD access is scoped by department; ordinary users can access only their own records.

## Implemented workflows

| Area | Implementation |
| --- | --- |
| Zero-Trust Vault | BCrypt passwords, JWT cookies, server-side session revocation, CSRF checks, resource ownership, private MinIO policy, AES-256-GCM encryption, SHA-256 integrity checks, upload bounds. |
| Document forensics | JPEG ELA, PNG/PDF structural checks, institution review, OCR masking, and a calibrated-model rejection hook. Training and held-out evaluation tools are included; automatic rejection stays off without an approved model. |
| SecureFee | Payment-reference requests, independent staff confirmation, generated PDF receipts, detached ECDSA signatures binding PDF hashes, disputes, resolutions, and persistent 24-hour HOD escalation. |
| Sentinel | Persistent failed-login events, temporary IP bans, affected session revocation, request/concurrency limits, offline CIDR geolocation import, and an administrator map. Unknown locations are explicitly identified. |
| Degree proofs | Browser-generated private secrets, issuer-signed credentials, Schnorr possession proofs, subgroup validation, audience-bound expiring challenges, single-use verification, and revocation. Neither Aadhaar nor marks enters the proof. |
| Phishing scanner | Downloaded, pinned DistilBERT model; local inference over overlapping text chunks. |
| Official assistant | Department-scoped verified sources, OCR draft import and human verification, local TF-IDF retrieval, sourced excerpts, and refusal when sources do not support an answer. This is extractive RAG. |
| PII and audit | Aadhaar/PAN pattern masking, OCR-redacted page rendering, serialized HMAC-linked audit events, restricted audit-table permissions, verification and independent checkpoint export. |
| Ephemeral viewer | Authenticated, integrity-checked, redacted page rendering; dynamically rasterized email/IP/time watermarks and 60-second browser views. Browser screenshot prevention cannot be guaranteed. |
| Voice detector | Downloaded Wav2Vec2 classifier, Librosa analysis, bounded WAV parsing and segmented local inference. Predictions require review. |
| Exposure monitoring | Administrator-imported authorized email-hash leak indexes, scheduled local matching, deduplicated alerts. It does not claim to crawl or comprehensively cover the dark web. |
| Infrastructure | Docker services, restricted database and storage credentials, private runtime network, non-root application containers, migrations, tests, setup scripts and CI configuration. |

The schema extends the original five tables to **15 application tables** for sessions, disputes, notifications, degree credentials, challenges, privacy requests and exposure monitoring. EF maintains an additional migrations-history table.

## Models and research data

The phishing and voice weights have been downloaded to ignored `models/` storage. Their exact revisions and SHA-256 checksums are tracked in [the model lock](config/models.lock.json). Runtime loading uses local files and safetensors; it does not execute model-repository code or call hosted inference APIs.

To recreate the local assets:

```powershell
.\.venv\Scripts\python.exe scripts/download_models.py
.\.venv\Scripts\python.exe scripts/download_datasets.py
```

The research downloader uses the authors' [FantasyID archive](https://zenodo.org/records/17063366) and the [CMU Enron corpus](https://www.cs.cmu.edu/~enron/). Both archives are downloaded locally; [the dataset lock](config/datasets.lock.json) records their sizes and hashes. FantasyID passed its publisher MD5 check. Enron has a locally recorded SHA-256, without a publisher checksum. Downloads and training are separate from runtime. Enron is not, by itself, a labeled phishing dataset. CASIA is an alternative research corpus, not required by the running pretrained phishing/voice services.

Document training expects separately prepared `train`, `validation`, and `test` directories, each containing `authentic/*.jpg` and `forged/*.jpg`. Preserve source-identity separation to prevent related images leaking between splits:

```powershell
.\.venv\Scripts\python.exe scripts/train_document_model.py datasets/prepared
```

This writes evaluation metrics and an unapproved policy to `models/ela-model.json`. It never enables rejection automatically. Benchmark results do not establish reliability for institutional certificates.

## Verification

```powershell
.\.tools\dotnet\dotnet.exe build tests/SecureShield.Tests -c Release
.\.tools\dotnet\dotnet.exe test tests/SecureShield.Tests -c Release
.\.venv\Scripts\python.exe -m pytest services/forensics -q
node --check src/SecureShield.Api/wwwroot/app.js
# Requires the local forensics service on port 8000, both models and OCR:
.\.venv\Scripts\python.exe scripts/smoke_forensics.py
# Requires the running local stack; creates synthetic test records:
.\.venv\Scripts\python.exe scripts/smoke_platform.py
```

Observed here: all 5 .NET tests and 27 Python tests pass; JavaScript syntax and Docker Compose configuration validation pass. EF reports no pending model changes and successfully generates the idempotent migration SQL. The updated Python environment passes dependency consistency checks; the prior dependency vulnerability check also passed. The live forensics HTTP smoke test passes authentication checks, ELA/document processing, OCR redaction, real local phishing/voice inference with the current dependencies, and sourced retrieval/refusal. These synthetic fixtures verify execution, not model accuracy. All fourteen interface views were previously exercised using explicit browser fixtures at desktop/mobile sizes; this does not validate backend integration. Database migration, container builds, and the full-stack smoke test still require a working Docker engine. Do not treat an unexecuted CI workflow as a passed check.

## Operating boundaries

Configure the institution's privacy contact, processing purposes, retention rules, source documents, authorized leak feeds, TLS, trusted-proxy handling, backups and recovery before real deployment. Privacy requests and account export are implemented; institutional correction/erasure decisions and actions must be handled by authorized administrators. This code does not certify DPDP compliance.

Receipt signatures are detached and verified with a trusted institutional public key; they are not embedded PAdES signatures. Degree proof identifiers are linkable across uses, and a verifier must create its own fresh challenge and check the expected audience. The custom proof implementation requires independent cryptographic review before production use.

MinIO is built from the upstream October 2025 security-patched source release rather than the older published container image. Review its upstream maintenance and licensing status before production; this is an isolated single-node development deployment. Details and references are in [operations](docs/OPERATIONS.md).
