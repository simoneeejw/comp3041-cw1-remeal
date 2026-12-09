# Runtime Opt-In Consent Architecture (Issue 2 Redesign)

## 1. Design Principle

Optional telemetry, analytics, and advertising SDKs remain disabled until the user provides explicit opt-in consent. Each data-processing purpose is controlled by an independent toggle defaulting to **Off**, presented in plain language without pre-ticked boxes. Declining optional data collection does not restrict core ordering or payment functionality, and preferences can be modified or withdrawn at any time via the in-app Privacy Dashboard.

## 2. Consent Initialization Flow

```
First launch
  |
  v
Start only essential components (ordering, payment, login)
  |   Firebase Analytics: OFF   Sentry: OFF   Advertising ID: not requested
  v
Privacy choices screen (before sign-in or at first need)
  [ ] Crash and error reports      (Sentry)             default: off
  [ ] Usage analytics              (Firebase Analytics) default: off
  [ ] Personalised ads             (advertising ID)     default: off
  [ Save my choices ]     [ Continue with essentials only ]
  |
  v
Store choice with timestamp and policy version (consent record, needed to show consent later)
  |
  v
Enable only the SDKs that were accepted
  |
  v
Privacy dashboard in Profile: change or withdraw any choice at any time
  -> withdrawing stops the SDK and, for analytics, requests deletion of collected data
```

## 3. SDK Gating Specification

| SDK / Permission | Default State | Technical Gating Mechanism | User-Facing Disclosure |
| :--- | :--- | :--- | :--- |
| Firebase Analytics | Disabled (`false`) | Set `firebase_analytics_collection_enabled` to `false` in `AndroidManifest.xml`; call `setAnalyticsCollectionEnabled(true)` only after opt-in | "Help us improve ReMeal by sharing anonymised app usage data." |
| Advertising ID (`AD_ID`) | Disabled / Removed | Strip `com.google.android.gms.permission.AD_ID` via `tools:node="remove"` or disable collection until explicit ad consent is granted | "Allow personalised promotions based on app activity. You can turn this off anytime." |
| Sentry Crash Reporting | Disabled (`false`) | Set `io.sentry.auto-init` to `false` in manifest; initialize programmatically only upon opt-in and scrub PII fields (`email`, `phone`) before transmission | "Send diagnostic crash reports to help resolve technical bugs. Personal details are excluded." |
| Credit-Bureau Sharing (Policy 3C) | Not Applicable | Remove third-party credit-bureau data sharing from Privacy Policy 3C; require separate explicit consent if ever introduced for a specific financial service | Not requested during standard food-ordering flows |

## 4. Regulatory and Ethical Alignment

* **PDPA 2010 Section 7 (Notice and Choice Principle):** Purpose, third-party recipient categories, and granular choices are presented at the point of collection rather than buried in a static policy link.
* **PDPA 2010 Section 8 (Disclosure Principle):** Non-essential third-party disclosures occur strictly after affirmative user authorization.
* **SE Code Clause 3.13:** Persisting timestamped consent records provides verifiable proof that user data is processed only in properly authorized ways.
* **Contextual Integrity (Nissenbaum, 2010):** Attaching an explicit opt-in transmission principle aligns optional telemetry flows (F3–F5) with user expectations in a food-ordering context.

## 5. Governance & Edge-Case Handling

* **Strict Denial:** Declining all optional toggles preserves full access to browsing, checkout, and order pickup.
* **Consent Withdrawal:** Revoking consent in the Privacy Dashboard immediately disables the corresponding SDK instance and queues an erasure request for previously collected analytics identifiers.
* **Policy Updates:** Incrementing the Privacy Policy version triggers a re-consent prompt on the next app launch.
* **Minors:** Under-18 accounts are restricted from advertising-ID profiling unless verified guardian consent is recorded.