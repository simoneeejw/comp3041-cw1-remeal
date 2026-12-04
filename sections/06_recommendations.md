## 6. Recommendations for Improving Ethical Standing

To move ReMeal from reactive legal disclaimers to defensible ethical engineering, we propose four technical recommendations grounded directly in our **Kantian**, **Rule Utilitarian**, and **SE Code** analysis, followed by an operational governance model for high-speed startup teams.

### 6.1 Concrete Engineering and Policy Recommendations

1. **Enforce Mandatory Allergen Schemas and Delivery-Safe Packaging (Issue 1):**
   Following Karma's proven merchant workflow, ReMeal should replace optional free-text descriptions with schema-validated listing fields (`allergen_flags`, `may_contain_default`, `prep_timestamp`, and `storage_guidance`) that block publication until completed, alongside an in-app allergen filter. For rider deliveries—which ReMeal already offers despite Terms 7.2.1 describing only in-person pickup—vendors must attach standardised allergen/ingredient stickers and mask customer PII (email and full phone number) on exterior receipts, directly remedying the exposure observed in our Hogan Bakery audit. *Grounding:* Satisfies **Kantian** informed consent and **Rule Utilitarian** harm prevention (SE Code Clauses 1.03, 1.04) while preserving the environmental utility of surplus food recovery.

2. **Harden Transport Security and Introduce Opt-In Telemetry (Issue 2):**
   To reconcile ReMeal's public Google Play Data Safety declaration ("Data isn't encrypted") with observed HTTPS/TLS behaviour and prevent future regressions, engineers should enforce an explicit Android `network_security_config.xml` setting `cleartextTrafficPermitted="false"` for `remeal.app` and system trust anchors, and update the Play Store Data Safety disclosure accurately. In parallel, non-essential SDKs observed in our passive PCAPdroid capture (Firebase Installations, Sentry performance telemetry, and Shorebird/advertising identifiers) must be gated behind an explicit runtime opt-in prompt rather than firing silently on launch, and Privacy Policy §3C should be narrowed to remove disproportionate credit-bureau sharing. *Grounding:* Upholds **Kantian** respect for user autonomy and contextual integrity (SE Code Clauses 3.12, 3.13) while reducing systemic privacy harm under **Rule Utilitarianism**.

3. **Restore Symmetrical Account Lifecycle and True Data Erasure (Issue 3):**
   ReMeal should implement our redesigned account architecture (Section 3.3): an explicit Terms acceptance checkbox at signup, a top-level "Delete Account" control equal in visibility to "Log Out", a high-contrast confirmation modal enumerating every erased data category (profile, order history, device IDs, and ad tokens), an external web deletion link complying with Google Play User Data policy, and an update to Terms 2.2 removing the email-only requirement. Support agents must also be trained not to equate logout with deletion. *Grounding:* Eliminates "Roach Motel" deception, fulfilling **Kantian** honesty and universalizability (SE Code Clauses 1.06, 6.07).

4. **Adopt Payment Reservation and Log-Backed Dispute Workflows (Issue 4):**
   Drawing on Too Good To Go's reservation-until-pickup model and Karma's order-linked complaint flow, ReMeal should authorise rather than immediately capture payment until collection, add a 15-minute grace/cancellation window, and provide an in-app photo-verified dispute ticket for spoiled or stapled delivery items. Crucially, Terms 7.2.2 should define "attributable delay" using user-visible server timestamps so ReMeal is no longer the sole opaque arbiter of system-induced delays. *Grounding:* Rebalances risk allocation in line with **Rule Utilitarian** trust preservation (Lee, Shin and Ham, 2026) and **SE Code** Clauses 1.02 and 3.01.

### 6.2 Embedding Ethical Review Gates into Agile CI/CD Sprints

Because startup engineering teams operate under tight delivery pressure—creating the "wrong addressee" and freedom constraints identified in Section 5—ethical safeguards must be automated into the agile lifecycle rather than left to individual heroics:

* **Automated CI/CD Security & Schema Gates:** Fail release builds automatically if cleartext HTTP is permitted in Android network configuration, if new third-party SDKs lack an opt-in feature flag, or if listing APIs accept payloads missing mandatory allergen fields.
* **Sprint "Definition of Done" Policy Parity Check:** Before any UI or workflow release (such as introducing Grab Express delivery or modifying account deletion), product and engineering leads must sign off on a lightweight parity check confirming that in-app behaviour, Play Store Data Safety disclosures, and Terms & Conditions match.
* **Escalation Log for Trade-Offs (Clause 3.01):** Maintain a version-controlled Architectural Decision Record (ADR) documenting safety and privacy trade-offs so engineers have a formal, auditable channel to escalate management-imposed risks without breaching confidentiality.

| Recommendation | Target Issue | Normative Grounding | SE Code Clauses | CI/CD / Governance Gate |
| :--- | :--- | :--- | :--- | :--- |
| Mandatory allergen schema, filter & masked delivery receipts | Issue 1 (Allergens & Freshness) | Kantian informed consent; Rule Utilitarian anaphylaxis prevention | 1.03, 1.04 | API JSON-schema validation test in CI |
| `network_security_config.xml` (no cleartext), Play Store sync & opt-in SDK consent | Issue 2 (Security & Privacy) | Kantian user autonomy; Rule Utilitarian privacy mitigation | 3.12, 3.13 | Release lint blocking cleartext HTTP & SDK opt-in check |
| 1-click deletion, erasure modal, Play Store web link & Terms 2.2 sync | Issue 3 (Dark Patterns & Docs) | Kantian non-deception & universalizability | 1.06, 6.07 | Release parity checklist (UI vs. T&Cs vs. Play Store) |
| Reserved-until-pickup payment, photo dispute flow & visible delay logs | Issue 4 (Accountability & Disputes) | Rule Utilitarian remedial trust; Kantian fair dealing | 1.02, 3.01 | Automated state-machine test & ADR risk-escalation log |
