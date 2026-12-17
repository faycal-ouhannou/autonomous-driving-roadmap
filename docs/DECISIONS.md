# Technical Decisions

## ADR-001 — One roadmap repository and one repository per project

- **Context:** 8 projects over 3 years need to be tracked and shown to recruiters.
- **Decision:** This repository tracks the program. Each project gets its own repository when it starts.
- **Consequence:** Each project stays focused and easy to review.

## ADR-002 — Python 3.12 for project work

- **Context:** Python 3.14 is installed by default. Some ML libraries (PyTorch, Ultralytics, ONNX) are better tested on 3.12, and Colab uses 3.12.
- **Decision:** Use Python 3.12 (`py -3.12`) in project virtual environments.
- **Consequence:** Same behavior locally and on Colab.

## ADR-003 — GitHub access over HTTPS

- **Context:** Windows with Git Credential Manager; the repository was already cloned over HTTPS.
- **Decision:** Use HTTPS instead of SSH keys.
- **Consequence:** Simpler setup. SSH can be added later if needed.

## ADR-004 — GPU training on Google Colab

- **Context:** The laptop has no GPU.
- **Decision:** Code and small tests locally, model training on Google Colab.
- **Consequence:** Checkpoints must be saved to Google Drive because Colab sessions are limited in time.