# US-03: Setup GAIN Development Environment

> 🟡 **Status: In Progress** | **Epic:** EPIC-02 AI Model & Food Detection Engine

[[Home]] > [[EPIC-02 AI Model and Food Detection]] > US-03

---

## User Story

> *As a **Developer**, I want to set up the GAIN local development environment so I can build and test the application.*

---

## Details

| Field | Value |
|---|---|
| **Issue ID** | GAIN-003 |
| **GitHub Issue** | [amitabhrepo #3](https://github.com/amitabhg/amitabhrepo/issues/3) |
| **Epic** | [[EPIC-02 AI Model and Food Detection]] |
| **Feature** | Development Environment Setup |
| **Assigned Role** | Developer |
| **Story Points** | 5 SP |
| **Priority** | High |
| **Sprint Week** | Week 1 |
| **Sprint Day** | Day 1-2 (01–04-May-2026) |
| **Status** | 🟡 In Progress |

---

## Description / Tasks

- [ ] Clone repository: `git clone https://github.com/itzdilip/G-A-I-N.git`
- [ ] Create new branch: `git checkout -b sprint1-docs`
- [ ] Install VS Code with Live Server extension
- [ ] Verify TensorFlow.js CDN loads in index.html
- [ ] Load Teachable Machine model files from `my_model/` (model.json, metadata.json, weights.bin)
- [ ] Confirm `index.html` opens without console errors in browser
- [ ] Configure GitHub repository access and push rights

---

## Acceptance Criteria

- [x] Dev environment running locally
- [x] Branch `sprint1-docs` created and pushed
- [x] Model files accessible: `my_model/model.json`, `my_model/metadata.json`
- [x] `index.html` loads with zero console errors
- [x] TensorFlow.js loads successfully in browser

---

## Tech Stack

| Component | Technology |
|---|---|
| AI Model | Teachable Machine (Google) |
| ML Runtime | TensorFlow.js |
| Frontend | HTML, CSS, Vanilla JavaScript |
| Hosting | GitHub Pages |
| Branch | `sprint1-docs` |

---

## Related Pages

- [[Home]] | Prev: [[US-02 Sprint Goals]] | Next: [[US-04 AI Model Integration]]