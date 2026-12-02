# Master Requirements and Decision Register
Version 0.1 | 2026-12-02 | Development baseline
Scope: simulated data only. Consolidated from agreed conversation requirements; reconcile with original blueprint, architecture and roadmap before production.

| ID | Requirement / decision | Status |
|---|---|---|
| REQ-001 | Separate private operations repository and future operations.polygel.co.jp portal; no public website changes | Agreed |
| REQ-002 | Sakura retains original customer mail and forwards copy to dedicated operations Gmail | Pending IT confirmation |
| REQ-003 | Classify, assign unique reference, deduplicate, preserve original Japanese inquiry, translate to English and extract requirements | Interactive proof of concept; automation pending |
| REQ-004 | Distribute English internal report to authorized India staff; retain reference on replies; match sender, thread and reference | Simulated proof of concept |
| REQ-005 | Preserve original English response; prepare Japanese customer draft; flag missing information and unsupported claims | Simulated proof of concept |
| REQ-006 | Four review views: original JP inquiry, EN translation, original EN response, editable JP customer draft | Prototype demonstrated |
| REQ-007 | Inspect attachments for type, grade and relevance; require explicit selection and approval; dummy documents only in tests | Retrieval and retransmission demonstrated; production validation pending |
| REQ-008 | Reject with mandatory reasons and instructions; translate instructions into EN; return to India and track revisions | Simulated proof of concept |
| REQ-009 | Approve exact body, subject, recipients and attachment versions; material changes invalidate approval | Interactive approval demonstrated; enforcement pending |
| REQ-010 | Separate internal English notification from customer-ready Japanese-only EML; no forwarding or manual copying; include approved PDFs | Outlook draft opening demonstrated; India compatibility pending |
| REQ-011 | Authorized India staff manually send from official Japan mailbox; no autonomous customer sending | Official mailbox access pending |
| REQ-012 | Verify sent evidence, recipient, timestamp, revision and attachments before closure; incomplete reports cannot close case | Confirmation retrieval demonstrated; independent verification pending |
| REQ-013 | Individual authentication, role-based permissions, audit history, secure storage and customer/inquiry tracking | Pending |
| REQ-014 | Treat email/attachments as untrusted; preserve chemical names, CAS, grades, units, prices; no invented specs or commitments | Agreed |
| REQ-COM-015 | Configurable mgmt@polygel.co.jp group; initial members jmtano@polygel.co.jp, khorikawa@polygel.co.jp, cshah@polygel.co.jp; India members TBD. CC internal release and completion report; BCC customer EML | Agreed; IT configuration and privacy review pending |
| REQ-COM-016 | Management edits Japanese draft without altering originals; record editor, timestamp, reason and diff; flag commercial/technical changes for India confirmation; reapprove before release | Agreed; full edit test pending |
| REQ-017 | Dashboard, customer records, inquiry history, opportunities, deadlines, reporting and approved technical references | Planned |
| REQ-018 | No credentials, real customer records or confidential attachments in GitHub; privacy/security review before live data | Mandatory |
| REQ-019 | No additional purchases, infrastructure changes or external sends without authorization | Mandatory |

## Decisions and open actions
- D-001: develop branch for initial work; main remains stable. No GitHub Pages deployment.
- D-002: frontend prototype first, simulated data only; backend choice deferred pending Sakura plan, PHP/MySQL, subdomain and access confirmation. Compare Python, Node.js, PHP and managed automation.
- D-003: existing Plus subscription and infrastructure first; evaluate API/Make only if required. Incremental expenditure target $0 until approval.
- D-004: functional AI roles 00 control, 01 inquiry/translation, 02 technical, 03 Japanese communications, 04 sales/lead management; not autonomous agents merely by separate chats.
- D-005: India shared operations address, designated senders/backups, email client/OS, official mailbox access and sent-folder evidence remain unconfirmed.
- D-006: management alias external forwarding, membership, costs and confidentiality must be confirmed with IT.
- D-007: unattended processing, retries, duplicate prevention, persistent records, authentication, approval integrity and error recovery remain untested.
- D-008: reconcile this baseline with original project documents before finalizing; no live pilot until privacy/security and acceptance gates pass.

## Acceptance gates
Phase 0: simulated two-way email, translation, matching, rejection/revision, attachment retrieval/retransmission, approval and Outlook EML opening demonstrated interactively. Final customer receipt, independent sent verification, India environment and full manual edit test outstanding.
Phase 1: templates, requirements, tracking and procedures approved.
Phase 2: controlled live pilot only after privacy/security review and explicit authorization; measure accuracy, response time, workload and failures.
Phase 3: secure portal, database, authentication and approval controls.
Phase 4: expand approved automation and reporting.
