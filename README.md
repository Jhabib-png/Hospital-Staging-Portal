# Hospital Staging Portal

**Julianne Habib | Rutgers University | Health Informatics, Fall 2025**

A reconstructed educational prototype of an intermediary hospital workflow portal inspired by Epic-based clinical environments. This independent project is not affiliated with Epic Systems.

## Why I built it
During my exposure to emergency department medical scribing, I became interested in how non-certified staff could coordinate patient movement without requiring broad access to the electronic health record. I wanted to explore a more structured workflow in which requests are staged and routed to the appropriate authorized professional before action is taken.

## Features
- Patient staging dashboard with searchable, filterable synthetic records.
- Four role-specific views: non-clinical staff, nurse, physician and administrator.
- Rules-based workflow agent that summarizes operational status, identifies documentation gaps and suggests review routing.
- Approval queue with role-specific approve/reject controls.
- Administrative audit history and access matrix.
- Browser-local demo persistence and reset functionality.

## Run locally
Open `index.html` in a modern browser, or serve the directory with `python3 -m http.server 8000` and visit `http://localhost:8000`.

## Try the workflow
1. Open Workflow agent as Non-clinical staff and analyze ST-1042.
2. Create a routed request and choose Authorized clinical review.
3. Switch the demo role to Nurse; open Approval queue and approve the request.
4. Inspect the updated patient staging board. Switch to Administrator to inspect audit events and the access matrix.

## Architecture
HTML, CSS and vanilla JavaScript; no packages, external services, API keys or backend. Synthetic seed data is stored in browser local storage. The workflow agent uses deterministic documentation rules, not a live LLM. Routing is automatic; authorization decisions remain manual.

## Publish with GitHub Pages
Create a public repository, upload these four source files, then select Settings → Pages → Deploy from a branch → main → / (root) → Save.

## Scope and limitations
This is a reconstructed portfolio demonstration, not recovered original source. It is not a medical device, clinical decision support system, Epic integration or HIPAA-compliant application. All identifiers and records are synthetic. Client-side role switching and audit history demonstrate concepts, not enforceable security: local storage is editable and accessible to browser users. A production system would require server-enforced access controls, authentication, secure EHR integration, validated workflows, tamper-resistant audit logs and privacy/security review. Never enter real patient information.
