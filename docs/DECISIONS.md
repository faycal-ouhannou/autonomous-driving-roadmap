# Technical Decisions

## ADR-001 — One roadmap repository and one repository per project

- **Context:** 8 projects over 3 years need to be tracked and shown to recruiters.
- **Decision:** This repository tracks the program. Each project gets its own repository when it starts.
- **Consequence:** Each project stays focused and easy to review.

## ADR-002 — Python 3.13 for project work

- **Context:** Google Colab runs Python 3.13 (checked on 2026-12-17: Python 3.13.18, PyTorch 2.14.1, CUDA 13.0, Tesla T4).
- **Decision:** Use Python 3.13 (`py -3.13`) in local virtual environments.
- **Consequence:** Same Python version locally and on Colab.
## ADR-003 — GitHub access over HTTPS

- **Context:** Windows with Git Credential Manager; the repository was already cloned over HTTPS.
- **Decision:** Use HTTPS instead of SSH keys.
- **Consequence:** Simpler setup. SSH can be added later if needed.

## ADR-004 — GPU training on Google Colab

- **Context:** The laptop has no GPU.
- **Decision:** Code and small tests locally, model training on Google Colab.
- **Consequence:** Checkpoints must be saved to Google Drive because Colab sessions are limited in time.