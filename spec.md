# E-Signature + Agreement Workflow Platform — MVP Engineering Specification (with Future-Proofing)

## 0) Purpose & Context
Tahoe Equity Partners (TEP) processes agreements frequently:
- NDAs
- Fee agreements (buyside opportunities)
- Retained search agreements
- Employment and contractor/vendor agreements

We need a standalone platform that starts simple (upload PDF → e-sign) but is architected so we do **not** close doors for:
- Phase 2: structured fields, templates, and reusable clauses
- Phase 3: AI-assisted document review, suggested edits, and redline workflows

This spec defines the MVP in a “Google-grade” style: clear requirements, system boundaries, security/compliance posture, data model, APIs, UX flows, and testability.

---

## 1) Goals / Non-Goals

### 1.1 MVP Goals
1. Upload an existing PDF.
2. Create a signing packet with 1+ signers.
3. Place signature/initial/date/text boxes (minimum: signature + date; ideally also initials + text).
4. Send signature requests by email with secure links.
5. Sign in browser on desktop/mobile.
6. Collect legally defensible evidence:
   - Audit trail
   - Timestamps
   - Signer identity (at least email verification; optional SMS/OTP)
   - Document integrity (hashing)
7. Store executed documents and provide download.
8. Basic admin + reporting: status, reminders, void/cancel, resend.

### 1.2 Future Goals (explicit doors to keep open)
- Field definitions as first-class objects (typed, required/optional, validation).
- Templates & clause libraries.
- Multi-party workflows: sequential signing, conditional routing, countersignature, witness/notary (later).
- Integrations: Google Drive, Box, Slack, CRM, webhooks, API keys.
- Document ingestion of third-party agreements (PDF/DOCX) with:
  - field detection
  - comparison / diff
  - AI recommendations (edits, risk flags, missing clauses)
  - redlining and negotiation workflows.

### 1.3 Non-Goals (MVP)
- Full word-processor editing of documents.
- Advanced identity proofing (KBA, government ID checks).
- Automated clause extraction or AI suggestions (explicitly Phase 3).
- Sophisticated permissions (beyond basic roles).
- Offline signing.
- “Deal room” features.

---

## 2) Product Requirements (MVP)

### 2.1 Users & Roles
- **Org Admin**: manage org settings, users, billing (if applicable), compliance settings.
- **Sender**: creates and sends envelopes/packets.
- **Signer**: signs documents via link.
- **Viewer** (optional MVP): read-only access to documents and status.

MVP can implement Admin + Sender + Signer. Viewer can be deferred but ensure ACL model supports it.

### 2.2 Core Objects
- **Organization**
- **User**
- **Document** (original PDF)
- **Envelope / Packet** (a signing instance: 1..N documents; MVP may start 1 document)
- **Recipient** (signer/countersigner)
- **Fields** (annotations placed on PDF pages)
- **Signature Events** (audit trail entries)
- **Finalized Artifact** (executed PDF + certificate)

### 2.3 Signing Workflow (MVP)
1. Sender uploads PDF.
2. Sender defines recipients (name + email; role=signer; ordering optional).
3. Sender places fields on the PDF:
   - Signature (required)
   - Date signed (auto-fill)
   - Initials (optional)
   - Text input (optional; e.g., name/title)
4. Sender sends envelope:
   - Recipients receive email with unique tokenized link.
   - Link opens signing UI.
5. Signer views doc, completes required fields, adopts signature (typed/drawn/uploaded), signs.
6. System locks envelope when complete:
   - Applies signature appearances to PDF.
   - Generates audit certificate.
   - Stores final PDF and certificate.
   - Notifies sender and all recipients (optional).
7. Sender can download final PDF, view audit trail.

### 2.4 Envelope States
- DRAFT
- SENT
- VIEWED (per recipient)
- IN_PROGRESS
- COMPLETED
- VOIDED / CANCELED
- EXPIRED (optional)

### 2.5 Notifications (MVP)
- Email: “Please sign”, “Reminder”, “Completed”, “Voided”.
- Reminder schedule (simple): sender can click “Send reminder”.
- Future: automated reminders (configurable cadence).

### 2.6 Search & Reporting (MVP)
- List envelopes with filters:
  - status
  - recipient email
  - document name
  - date range
- Envelope detail page:
  - recipients + statuses
  - audit trail
  - download executed PDF
  - resend/remind
  - void

---

## 3) UX Requirements (MVP)

### 3.1 Sender UI
- Dashboard: list envelopes and statuses.
- Create envelope wizard:
  1) Upload PDF (drag/drop)
  2) Add recipients
  3) Prepare fields (PDF viewer + field palette)
  4) Review + send
- Field placement:
  - PDF page thumbnails (left)
  - main page viewer (center)
  - palette (right): signature/date/initial/text
  - drag-and-drop + resize
  - snap-to-grid optional
  - assign each field to a recipient (dropdown)
- Review:
  - show required fields summary per signer
  - validate “no required fields missing”
- Post-send:
  - view link to envelope page + actions (remind, void)

### 3.2 Signer UI
- Branded signing page with org logo + doc title.
- Stepper:
  - “Review”
  - “Fill required fields”
  - “Finish”
- Adopt signature:
  - typed name → signature font
  - drawn via touch/mouse
  - upload image (optional)
- Auto-scroll to required fields; “Next” button.
- Mobile friendly; no account required.

---

## 4) Architecture Overview

### 4.1 High-Level Components
- **Web App (Sender)**: React/Next.js (or similar).
- **Signing App (Signer)**: could be same web app route; must be fast and minimal.
- **API Backend**: REST/GraphQL; recommended REST for MVP.
- **Database**: Postgres (primary), with JSONB for flexible field payloads.
- **Object Storage**: S3-compatible for PDFs, executed PDFs, audit certificates.
- **PDF Service**: server-side service for:
  - rendering page images/thumbnails
  - applying appearances to PDF
  - hashing and certificate generation
- **Email Service**: SendGrid/Postmark/AWS SES.

### 4.2 Key Future-Proofing Principles
1. **Document as immutable artifact**: store original PDF bytes; compute SHA-256 on upload.
2. **Envelope is a composition**: Envelope references a Document version + field placements.
3. **Fields are typed + versioned**: even if MVP only needs signatures, represent fields generically:
   - type, coordinates, page, assignedRecipientId, required, validation rules, value.
4. **Events are append-only**: audit trail is an event log (cannot be mutated).
5. **Rendering pipeline is deterministic**: executed PDF is reproducible from:
   - original PDF
   - field placements
   - captured values
   - appearance rules
6. **Prepare for doc editing later**: keep “source format” concept:
   - For now: PDF only
   - Later: DOCX ingestion and conversion; maintain a `source_type` and `conversion_artifacts`.

---

## 5) Data Model (Proposed)

### 5.1 Tables (Postgres)
#### organizations
- id (uuid)
- name
- branding_json (logo_url, primary_color)
- created_at, updated_at

#### users
- id (uuid)
- org_id (fk)
- email (unique per org)
- name
- role (admin|sender|viewer)
- password_hash (if auth local; or use SSO later)
- created_at, updated_at

#### documents
- id (uuid)
- org_id (fk)
- filename
- mime_type (=application/pdf)
- storage_key_original
- sha256_original
- page_count
- created_by_user_id
- created_at

#### envelopes
- id (uuid)
- org_id (fk)
- document_id (fk)  // MVP: 1 document; future: envelope_documents join table
- title
- status (draft|sent|in_progress|completed|voided|expired)
- created_by_user_id
- sent_at
- completed_at
- voided_at
- void_reason (nullable)
- settings_json (reminders, expiration, ordering rules)
- created_at, updated_at

#### recipients
- id (uuid)
- envelope_id (fk)
- ordinal (int) // used for sequential signing; null/0 means parallel
- role (signer|cc|approver) // MVP signer only; keep enum extensible
- name
- email
- status (pending|viewed|signed|declined)
- auth_method (email_link|email_otp|sms_otp) // MVP: email_link
- signer_ip_first_seen (nullable)
- viewed_at, signed_at
- token_hash // store hash of access token; do not store raw token
- created_at, updated_at

#### fields
- id (uuid)
- envelope_id (fk)
- recipient_id (fk)
- type (signature|initials|date|text|checkbox|dropdown) // MVP subset
- page_number (int)
- x (float)  // normalized [0..1] relative to page width
- y (float)  // normalized [0..1] relative to page height
- w (float)
- h (float)
- required (bool)
- label (nullable)
- metadata_json (font, maxLen, validationRegex, etc.)
- created_at, updated_at

#### field_values
- id (uuid)
- field_id (fk)
- envelope_id (fk)
- recipient_id (fk)
- value_json // e.g. {type:"drawn", svg:"...", typedName:"..."} or {text:"..."}
- captured_at
- device_fingerprint (nullable)
- ip_address
- user_agent
- created_at

#### envelope_artifacts
- id (uuid)
- envelope_id (fk)
- type (executed_pdf|certificate_pdf|certificate_json|thumbs_zip)
- storage_key
- sha256
- created_at

#### audit_events (append-only)
- id (uuid)
- envelope_id (fk)
- actor_type (sender|recipient|system)
- actor_id (nullable uuid)
- event_type (created|sent|viewed|field_completed|signed|completed|reminded|voided|downloaded)
- event_payload_json
- ip_address (nullable)
- user_agent (nullable)
- occurred_at (timestamp)

### 5.2 Key Design Notes
- Use normalized coordinates for fields so PDF rendering at different DPI is stable.
- Store tokens hashed; use short-lived signed JWT for access with refresh via magic link token.
- Event log ensures audit integrity and future compliance features.

---

## 6) APIs (MVP)

### 6.1 Auth
- POST /auth/login
- POST /auth/logout
- POST /auth/magic-link (optional for sender)
- GET /sign/:envelopeId/:token (signer entry)

### 6.2 Documents
- POST /documents (multipart upload)
  - returns document_id, page_count, thumbnails job id
- GET /documents/:id
- GET /documents/:id/pages/:n/image (signed URL or proxied)

### 6.3 Envelopes
- POST /envelopes
- GET /envelopes?status=&q=&from=&to=
- GET /envelopes/:id
- PATCH /envelopes/:id (title/settings)
- POST /envelopes/:id/recipients
- POST /envelopes/:id/fields
- POST /envelopes/:id/send
- POST /envelopes/:id/remind
- POST /envelopes/:id/void

### 6.4 Signing
- GET /sign/envelopes/:id (token-authenticated, signer view model)
- POST /sign/envelopes/:id/fields/:fieldId/value
- POST /sign/envelopes/:id/complete (signer final submit)
- GET /sign/envelopes/:id/artifacts/executed (after completion)

### 6.5 Artifacts & Audit
- GET /envelopes/:id/audit
- GET /envelopes/:id/artifacts (list)
- GET /envelopes/:id/artifacts/:artifactId/download

### 6.6 Webhooks (future-proof; optional MVP stub)
- POST /webhooks (register)
- On events: envelope.sent, envelope.completed, envelope.voided

---

## 7) PDF Handling & Signature Application

### 7.1 Rendering
- On upload:
  - Validate PDF, compute sha256, extract page count.
  - Generate page thumbnails (async job).
  - Store thumbnails in object storage.

### 7.2 Field Coordinate System
- Store coordinates normalized to PDF page size.
- When rendering:
  - convert normalized coords to PDF points.
  - place signature appearance images/text at correct locations.
- Handle rotated pages (common in scans). Ensure PDF service normalizes rotation.

### 7.3 Signature Appearance (MVP)
- For typed signatures:
  - render with a signature-style font (licensed or open source)
- For drawn signatures:
  - store as SVG path; render to PNG for embedding.
- For date:
  - ISO timestamp formatted in org locale (default: YYYY-MM-DD).
- Stamp each signature with:
  - signer name
  - signed timestamp
  - optional “Digitally signed via [platform]”

### 7.4 Document Integrity
- On upload compute `sha256_original`.
- On completion compute `sha256_executed`.
- Include both hashes in certificate.

---

## 8) Audit Trail & Legal Defensibility (MVP Baseline)

### 8.1 Audit Events to Capture
- Envelope created (who, when)
- Document uploaded (hash, filename)
- Envelope sent (sender, recipients)
- Recipient viewed (timestamp, ip, user agent)
- Field values captured (timestamp per field, ip, ua)
- Recipient signed (timestamp, ip, ua)
- Envelope completed (timestamp)
- Envelope voided (who, reason, timestamp)

### 8.2 Certificate
Generate a certificate (PDF + JSON) that includes:
- Envelope id, title
- Document name + original sha256
- Executed sha256
- Recipient identities (name/email)
- Signing timestamps and IPs
- Event log summary
- System time source statement

---

## 9) Security & Compliance

### 9.1 Security Requirements (MVP)
- TLS everywhere.
- Encrypt at rest (S3 SSE + DB encryption if available).
- Short-lived signer sessions; tokenized link:
  - random 128-bit token in URL
  - token stored hashed
  - ability to revoke token (void)
- RBAC for sender/admin endpoints.
- Secure download links (signed URLs, time-limited).
- Rate limiting on signing endpoints.
- Logging and monitoring:
  - auth failures
  - suspicious repeated token attempts

### 9.2 Data Retention
- Configurable retention policy per org (future).
- MVP default: retain indefinitely (or 7 years configurable later).
- Deletion: allow admin to delete envelopes/docs (optional MVP). If deferred, design schema to support deletion markers.

### 9.3 Privacy
- PII: signer name, email, IP addresses.
- Explicitly document IP collection in UI/legal.

---

## 10) Operational Requirements

### 10.1 Performance Targets (MVP)
- Upload-to-edit ready: < 10 seconds for typical ~5MB PDF (thumbnail generation can continue async).
- Signer page loads: < 2 seconds on broadband once assets cached.
- Signing completion and PDF finalization: < 10 seconds (async acceptable with “Processing…”).

### 10.2 Reliability
- 99.9% monthly target for signing path (later).
- Use idempotent send and sign completion operations.

### 10.3 Observability
- Structured logs with envelope_id.
- Metrics:
  - envelope creation/sent/completion counts
  - completion time distribution
  - email deliverability
  - PDF service success/failure rate
- Tracing (OpenTelemetry) optional MVP but keep instrumentation hooks.

---

## 11) Technology Choices (Recommended)

### 11.1 Frontend
- Next.js (React) + TypeScript
- PDF viewer: PDF.js for rendering; custom overlay for fields.

### 11.2 Backend
- Node.js (NestJS/Express) or Python (FastAPI). Either is fine; pick based on team preference.
- Postgres + Prisma/SQLAlchemy
- Background jobs: Redis + BullMQ/Celery
- Object storage: AWS S3 (or GCP/Azure equivalent)

### 11.3 PDF Processing
- Option A (preferred): mature library/tooling
  - PDFium for rendering thumbnails
  - qpdf for validation
  - a PDF stamping library (e.g., iText alternatives, pdf-lib for Node, or a commercial lib if needed)
- Option B: Use a dedicated microservice in a language with best PDF tooling.

Design as a separate service boundary from day 1 (even if deployed as one repo) to avoid entangling core app logic with heavy PDF ops.

---

## 12) Future Iterations — How MVP Must Not Block Them

### 12.1 Phase 2: Fields & Templates
- Fields already exist as typed objects (done).
- Add:
  - template_documents
  - template_fields
  - clause library (optional)
- Add “roles” (Client, TEP Signer) for reusable placement.

### 12.2 Phase 3: Edits / Recommendations / Negotiation
Key door-openers:
1. **Versioned document model**
   - documents can have `version` and `parent_document_id`.
2. **Source format awareness**
   - store `source_type` (pdf|docx)
   - store `extraction_artifacts` (text extraction, layout)
3. **Diff & Redline model**
   - represent changes as operations on text spans or DOCX runs
   - store redlines as structured objects
4. **AI analysis pipeline**
   - queue-based processing
   - prompt + output stored as artifacts
   - human-in-the-loop accept/reject suggestions
5. **Policy + playbooks**
   - e.g., “NDA playbook”, “Fee agreement playbook”
   - clause preferences, risk thresholds, fallback language

### 12.3 Integration Readiness
- Webhooks for envelope events.
- API keys per org (future).
- Document import/export connectors.

---

## 13) Acceptance Criteria (MVP)

### 13.1 Functional
- Sender can upload a PDF and create an envelope.
- Sender can add 1+ recipients.
- Sender can place at least signature + date fields for each recipient.
- Sender can send envelope; signer receives email and can sign on mobile/desktop.
- Executed PDF includes visible signatures and dates in correct locations.
- Envelope status changes correctly and is visible in dashboard.
- Audit certificate downloadable and includes hashes + event summary.
- Sender can void an envelope; signer link stops working.

### 13.2 Security
- Signer links are unguessable and time-limited or revocable.
- API endpoints enforce org isolation.
- Document downloads require auth (sender/admin) or valid signer token.

### 13.3 Quality
- Handles common PDFs:
  - scanned pages
  - rotated pages
  - multi-page docs (at least up to 50 pages)
- Graceful errors and retries for PDF processing and email delivery.

---

## 14) Test Plan (MVP)

### 14.1 Unit Tests
- Field coordinate conversion correctness.
- Envelope state machine transitions.
- Token generation/verification and revocation.
- Audit event generation and immutability.

### 14.2 Integration Tests
- Upload PDF → generate thumbnails.
- Create envelope → add recipients/fields → send.
- Signer completes → executed PDF + certificate generation.
- Void flow and access revocation.

### 14.3 Security Tests
- Token brute force rate limit.
- Cross-org access attempts.
- Signed URL expiration enforcement.

### 14.4 Load/Perf (basic MVP)
- Concurrent signing sessions (e.g., 50 parallel signers).
- PDF finalization throughput.

---

## 15) MVP Delivery Plan (Suggested Milestones)
1. Foundations:
   - auth, orgs, storage, doc upload + hash
2. Envelope composer:
   - recipients, field placement UI, saving fields
3. Email send + signer flow:
   - magic link + signing UI + field value capture
4. Finalization:
   - PDF stamping + certificate + artifacts
5. Dashboard + management:
   - list/detail, remind/resend/void
6. Hardening:
   - audit integrity, monitoring, security pass, edge cases

---

## 16) Open Questions (Engineering should decide early, but don’t block MVP)
- Will we support sequential signing in MVP or parallel only?
- Do we require signers to confirm via email OTP (vs link-only)?
- Do we support multiple documents per envelope in MVP?
- Do we need “TEP internal countersignature” common pattern baked in as a template later?

End of spec.
