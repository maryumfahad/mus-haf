# Forex Broker CRM (Internal-Only) — Complete Super Admin Blueprint

## 1) Product Goal
Build an **internal, no-third-party-API CRM** for a forex brokerage where Super Admin has full operational control over client lifecycle, sales, compliance, dealing support, finance operations, IB/affiliate management, and reporting.

This blueprint is designed to be implementable as a web app with role-based dashboards and strict auditability.

---

## 2) User Roles & Permissions

### Core roles
- **Super Admin**: full access; creates firms/brands/offices; controls all settings and overrides.
- **Broker Admin**: office-level configuration and operational supervision.
- **Sales Manager**: manages sales teams, leads, and KPIs.
- **Sales Agent**: lead handling, pipeline progression, call notes/tasks.
- **KYC/Compliance Officer**: document checks, sanctions/PEP flags, approval workflow.
- **Finance Officer**: manual deposit/withdraw approvals, wallet adjustments, reconciliation.
- **Risk/Dealing Analyst**: account risk rules, exposure monitoring, suspicious behavior flags.
- **Support Agent**: ticketing and complaint handling.
- **IB Manager**: partner onboarding, commission plans, payout approvals.
- **Read-only Auditor**: immutable access to logs/reports.

### Permission model
- RBAC with granular actions (`view`, `create`, `approve`, `reject`, `export`, `override`, `delete`).
- Row-level constraints by office/brand/country/team.
- Time-bound privileged elevation (e.g., emergency override valid for 30 minutes).

---

## 3) End-to-End Functional Modules

## A. Super Admin Control Center
- Global settings: brands, legal entities, offices, currencies, time zones.
- Master data dictionaries: lead sources, campaign tags, KYC document types, reason codes.
- Feature toggles by office.
- Approval matrix builder per process.
- Central policy engine (limits, thresholds, lock rules).

## B. Lead & CRM Pipeline
- Lead capture form (manual/import).
- Bulk lead import with validation and deduplication.
- Assignment rules: round-robin, weighted, VIP routing, region/language routing.
- Pipeline stages:
  1. New
  2. Contacted
  3. Qualified
  4. KYC Pending
  5. KYC Approved
  6. First Deposit Pending
  7. Active Client
  8. Dormant
  9. Churned
- Activities: calls, notes, follow-ups, reminders.
- SLA timers and breach alerts.

## C. Client Onboarding & KYC (Internal Review)
- Client profile: personal data, employment, source of funds, risk profile.
- Document center: ID, proof of address, selfie/liveness upload (manual review only).
- Verification queues with dual-control approval.
- Risk scoring: geography, funding pattern, behavior rules.
- Enhanced due diligence path for high-risk clients.
- Periodic KYC refresh schedule.

## D. Trading Account Administration (Internal Ledger Link)
- Create and manage client trading accounts metadata (platform account ID field, but no API sync).
- Account groups: standard/ECN/VIP/islamic/demo.
- Leverage and margin profile requests/approvals.
- Manual status controls: active/read-only/blocked/closed.
- Internal ledger mapping to account(s).

## E. Finance Operations (No External Gateway Integration)
- Manual deposit requests with proof upload.
- Manual withdrawal requests and approval chain.
- Multi-step approval (maker-checker-supervisor).
- Internal wallets and journals:
  - Client wallet
  - Bonus wallet
  - Commission wallet
- Adjustments: credit/debit with mandatory reason and attachment.
- Reconciliation tools against uploaded bank statements (CSV/PDF record indexing).
- Cashier dashboard with pending queues and aging.

## F. IB / Affiliate Management
- IB onboarding + KYC.
- Commission plans:
  - Lot-based rebates
  - Revenue share
  - Tiered plans
- Referral tree visualization (multi-level).
- Commission accrual, approval, and payout batches (manual payout entries).
- Dispute workflow for commission corrections.

## G. Compliance & Risk Monitoring
- Rule engine for suspicious events:
  - Unusual deposit/withdraw sequence
  - Frequent account detail changes
  - Geographic mismatch
  - Excessive bonus abuse indicators
- Watchlist management (internal list upload).
- Case management:
  - Create case
  - Assign investigator
  - Add evidence
  - Decision + action log
- Freeze/unfreeze client or wallet actions with mandatory justification.

## H. Ticketing & Client Support
- Ticket intake categories (technical, finance, KYC, complaint, IB).
- Priority matrix + SLA.
- Internal notes vs client-visible notes.
- Escalation paths to compliance/finance/admin.
- Post-resolution QA tagging and root-cause labels.

## I. Internal Messaging & Notification Center
- In-app notifications.
- Template engine for email/SMS placeholders (stored; dispatch can remain manual/internal queue).
- Event-driven notifications for approvals, rejections, missing docs, SLA breaches.

## J. Reporting & BI
- Operational dashboards:
  - Lead conversion funnel
  - KYC approval time
  - Deposit/withdraw approval time
  - Active vs dormant clients
  - IB revenue contribution
- Compliance dashboards:
  - Open investigations
  - High-risk client counts
  - KYC refresh due list
- Finance dashboards:
  - Net flows by date/country/office
  - Wallet balances and adjustments
- Export center (CSV/XLSX/PDF).

## K. Audit, Governance, and Security
- Immutable audit logs for every create/update/delete/approve/reject/login.
- Full actor metadata: user, role, IP, user-agent, timestamp, before/after snapshot.
- Data retention policies (e.g., 7 years for compliance records).
- PII field masking by role.
- Session policies: MFA, password history, lockout, inactivity timeout.

---

## 4) Critical Workflows (Must-Have)

1. **Lead-to-Client workflow**
   - Capture/import lead → assign agent → contact outcomes → KYC submission → compliance approval → trading account activation.

2. **Deposit workflow (manual)**
   - Client request + proof → finance review → compliance check (if threshold exceeded) → approval → wallet credit → audit log.

3. **Withdrawal workflow (manual)**
   - Client request → balance/risk checks → dual approval → wallet debit → status update.

4. **High-risk escalation**
   - System rule triggers alert → case opened → account/wallet freeze optional → investigation decision → close with action.

5. **IB commission cycle**
   - Daily accrual compute → manager review → correction pass → approval batch → payout record posting.

---

## 5) Data Model (High-Level Entities)
- `users`, `roles`, `permissions`, `user_role_assignments`
- `brands`, `offices`, `teams`
- `leads`, `lead_activities`, `lead_assignments`, `pipeline_stage_history`
- `clients`, `client_addresses`, `client_risk_profiles`
- `kyc_documents`, `kyc_reviews`, `kyc_decisions`
- `trading_accounts`, `account_group_configs`, `account_status_history`
- `wallets`, `wallet_transactions`, `manual_adjustments`
- `deposit_requests`, `withdrawal_requests`, `approval_steps`
- `ib_partners`, `ib_referrals`, `commission_plans`, `commission_accruals`, `commission_payouts`
- `risk_rules`, `risk_alerts`, `compliance_cases`, `case_events`
- `tickets`, `ticket_comments`, `sla_events`
- `notification_templates`, `notifications`
- `audit_logs`, `file_attachments`

---

## 6) Suggested Tech Stack (Internal Deployment)
- **Backend**: Node.js (NestJS) or Python (Django/FastAPI).
- **Frontend**: React + TypeScript + admin UI framework.
- **Database**: PostgreSQL.
- **Queue/Jobs**: Redis + BullMQ / Celery.
- **Storage**: S3-compatible object storage (or on-prem equivalent).
- **Auth**: Internal IdP or application-managed MFA.
- **Observability**: structured logs + metrics + audit stream.

---

## 7) Non-Functional Requirements
- 99.9% uptime target for internal operations.
- Full timezone correctness for multi-office teams.
- Soft delete for business records; hard delete only for non-regulated data.
- Field-level encryption for sensitive PII.
- End-to-end traceability for approvals.
- Report generation under 30 seconds for standard date ranges.

---

## 8) MVP Delivery Plan (12–16 weeks)

### Phase 1 (Weeks 1–4)
- Auth + RBAC
- Super admin settings
- Lead pipeline + activities
- Basic client profile

### Phase 2 (Weeks 5–8)
- KYC module + review queues
- Manual deposit/withdraw workflows
- Wallet ledger and approvals

### Phase 3 (Weeks 9–12)
- IB module + commission engine (v1)
- Ticketing + notifications
- Core dashboards + exports

### Phase 4 (Weeks 13–16)
- Compliance/risk case management
- Advanced reporting
- Security hardening + UAT + rollout

---

## 9) “Nothing Left Behind” Readiness Checklist
- [ ] Every workflow has maker-checker approvals where needed.
- [ ] All state changes are logged in immutable audit logs.
- [ ] All critical lists are filterable/exportable.
- [ ] All queues have SLA timers and escalation rules.
- [ ] All financial adjustments require reason + attachment.
- [ ] All privileged actions require re-auth or MFA step-up.
- [ ] Disaster recovery and backup restore tested.
- [ ] Role-by-role UAT sign-off completed.

---

## 10) What “No API Integration” Means in This Design
- No dependency on external payment gateways, trading platform APIs, KYC vendors, or messaging APIs for core operation.
- All entries are managed internally through controlled forms, imports, and approval queues.
- Data import/export remains file-based (CSV/XLSX/PDF) and auditable.
