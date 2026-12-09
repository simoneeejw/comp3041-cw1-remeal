## 6. Recommendations for Improving Ethical Standing

To move ReMeal from reactive legal disclaimers to defensible ethical engineering, we propose four recommendations grounded in our **Kantian**, **Rule Utilitarian**, and **SE Code** analysis, paired with agile governance gates for startup engineering teams.

### 6.1 Grounded Engineering and Policy Recommendations

1. **Enforce Mandatory Allergen Schemas and Delivery-Safe Packaging (Issue 1):**
   Adopt our JSON Schema (`figure/figure_issue1_allergen_schema.json`) requiring `contains`, `may_contain`, `allergen_free_confirmed`, `consume_by`, `storage`, and `substitution_rule` before any listing publishes, paired with on-device allergen filtering (protecting health data under Privacy Policy §1D). For rider deliveries, vendors must attach allergen labels and mask customer email and phone numbers on exterior receipts. *Grounding:* Satisfies **Kantian** informed consent (including for indirect gift recipients) and **Rule Utilitarian** harm prevention (SE Code Clauses 1.03, 1.04) while preserving food-waste reduction.

2. **Harden Transport Security and Gate Third-Party SDKs Behind Opt-In Consent (Issue 2):**
   Deploy our `evidence/m2_network_logs/network_security_config.xml` (`cleartextTrafficPermitted="false"`), update the Google Play Data Safety label to match observed TLS behaviour, and implement our runtime opt-in architecture (`evidence/m2_network_logs/consent_blueprint.md`) so Firebase Analytics, Sentry (with PII scrubbed), and advertising IDs remain disabled until explicit user consent is logged. Narrow Privacy Policy §3C to remove credit-bureau sharing. *Grounding:* Upholds **Kantian** user autonomy and Nissenbaum's contextual integrity (Clauses 3.12, 3.13; PDPA 2010/2024) while minimising systemic privacy harm under **Rule Utilitarianism**.

3. **Restore Symmetrical Account Deletion and Documentation Parity (Issue 3):**
   Implement our redesigned account lifecycle (`evidence/m3_ui_mockups/total.png`): an explicit Terms checkbox at signup, a top-level "Delete account" button beside "Log out", a high-contrast erasure modal listing every deleted data category, an external web deletion link complying with Google Play policy, updated Terms 2.2, and support training so logout is never equated with deletion. *Grounding:* Eliminates "Roach Motel" deception, fulfilling **Kantian** honesty and universalizability (Clauses 1.06, 6.07).

4. **Adopt Payment Reservation and Log-Backed Dispute Workflows (Issue 4):**
   Replace immediate payment lock-in with our Figure 4.2 state machine (inspired by Too Good To Go and Karma): authorise rather than capture payment until collection, provide a 15-minute grace period and pre-slot cancellation, enable 24-hour photo-verified disputes with one appeal, and define "attributable delay" in Terms 7.2.2 using user-visible server timestamps. *Grounding:* Restores **Rule Utilitarian** remedial trust (Lee, Shin and Ham, 2026) and **SE Code** Clauses 1.02 and 3.01.

### 6.2 Agile CI/CD Ethical Review Gates for Startups

To overcome startup time pressure and the "wrong addressee" barrier, ethical checks should be automated into CI/CD sprints:

* **Automated Build Gates:** Fail CI builds if release configs allow cleartext HTTP, if non-essential SDKs lack opt-in flags, or if listing APIs accept payloads missing mandatory allergen fields.
* **Release Policy-Parity Check:** Require product and engineering sign-off verifying that UI flows (such as delivery or deletion), Play Store Data Safety disclosures, and Terms match before release.
* **Clause 3.01 Escalation Log:** Record safety and privacy trade-offs in version-controlled Architectural Decision Records (ADRs) so engineers can formally escalate management-imposed risks.

| Recommendation | Target Issue | Normative Grounding | SE Code Clauses | CI/CD / Governance Gate |
| :--- | :--- | :--- | :--- | :--- |
| Mandatory allergen schema, on-device filter & masked receipts | Issue 1 (Allergens & Freshness) | Kantian informed consent; Rule Utilitarian anaphylaxis prevention | 1.03, 1.04 | API JSON-schema validation test in CI |
| `evidence/m2_network_logs/network_security_config.xml`, Play Store sync & opt-in SDKs | Issue 2 (Security & Privacy) | Kantian autonomy & contextual integrity; Rule Utilitarian privacy | 3.12, 3.13 | Release lint blocking cleartext HTTP & SDK opt-in check |
| 1-click deletion, erasure modal, web link & Terms 2.2 sync | Issue 3 (Dark Patterns & Docs) | Kantian non-deception & universalizability | 1.06, 6.07 | Release parity checklist (UI vs. T&Cs vs. Play Store) |
| Reserved payment, Figure 4.2 dispute flow & visible delay logs | Issue 4 (Accountability & Disputes) | Rule Utilitarian remedial trust; Kantian fair dealing | 1.02, 3.01 | Automated state-machine test & ADR risk-escalation log |
