# Network Traffic Audit & Privacy Compliance Tables (Issue 2)

## A. Capture Methodology and Scope

* **Capture Tool:** PCAPdroid (Android non-root VPN capture mode, without TLS interception/decryption), archived in `PCAPdroid_29_11_22_45_27.csv`.
* **Capture Window:** 29 November 2026, 22:40:53 to 22:43:58 (UTC+08:00; duration: 3 minutes 5 seconds).
* **Traffic Volume:** 280 total network flows—272 directly attributed to `app.remeal.user` (`UID 10139`) and 8 system-level DNS/TLS flows resolving the same five hostnames.
* **Analytical Scope & Limitations:**
  1. Because TLS traffic was not decrypted, the audit verifies destination hostnames (via DNS/SNI), transport protocols, ports, and byte volumes rather than encrypted payload contents.
  2. Findings from a single 3-minute session serve as empirical case evidence of runtime behaviour on version 1.1.18 rather than an exhaustive trace of all possible user journeys.
  3. The absence of direct ad-network connections during this window indicates no immediate ad-bid traffic on startup, but does not rule out ad-ID usage in other app flows.

## B. Table 3.2-1: External Endpoints Contacted by `app.remeal.user`

| Destination Host | App Flows | Protocol / Port | Bytes Sent | Bytes Received | Empirical Observation |
| :--- | :---: | :--- | :---: | :---: | :--- |
| `remeal.app` | 267 | HTTPS / TLS (443) | 335,454 | 3,314,282 | First-party backend API hosted behind Cloudflare CDN; payload encrypted. |
| `m.stripe.com` | 2 | HTTPS (443) | 3,608 | 14,636 | Stripe payment SDK telemetry/endpoint contacted prior to checkout. |
| `firebaseinstallations.googleapis.com` | 1 | HTTPS (443) | 2,141 | 4,964 | Google Firebase Installation ID (FID) service initialized automatically on launch (corroborates Figure 2.3.3). |
| `o4507535333720064.ingest.de.sentry.io` | 1 | HTTPS (443) | 2,037 | 5,045 | Sentry diagnostic ingest server hosted in Germany (corroborates Figure 2.3.4). |
| `api.shorebird.dev` | 1 | HTTPS (443) | 1,193 | 6,232 | Shorebird Flutter over-the-air (OTA) code-push service queried at startup. |

* **Protocol Breakdown (272 App Flows):** HTTPS: 139 | TLS: 110 | TCP (Port 443): 23 | Cleartext HTTP (Port 80): 0.
* **Key Takeaway:** While all 272 live app flows operated over port 443 (HTTPS/TLS) during passive testing, ReMeal's public Google Play Data Safety page still declares *"Data isn't encrypted"*, creating a transparency contradiction that should be resolved via an explicit `network_security_config.xml` (`cleartextTrafficPermitted="false"`) and an updated Play Store disclosure. *(Methodological note: following Part 1 feedback on unauthorized APK decompilation, Part 2 relies strictly on this passive on-device capture and public disclosures rather than binary inspection.)*

## C. Table 3.2-2: Contextual Integrity Evaluation (Nissenbaum, 2010)

* **Social Context:** Purchasing discounted surplus food from local merchants.
* **Entrenched Informational Norms:** Contact and payment details are transmitted to the merchant and payment processor strictly to fulfil the order, governed by transparent disclosure and user choice.

| Flow ID & Purpose | Sender | Recipient | Subject | Information Type | Observed Transmission Principle | Contextual Norm Alignment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **F1:** Order fulfilment | ReMeal app | `remeal.app` backend & merchant | Buyer | Name, phone number, order details | Necessary for order fulfilment; transmitted over TLS | **Aligned** |
| **F2:** Payment processing | ReMeal app | Stripe (`m.stripe.com`) | Buyer | Payment & device anti-fraud signals | Required for payment verification; transmitted over TLS | **Aligned** |
| **F3:** Analytics & device IDs | ReMeal app | Google / Firebase | Buyer | Firebase Installation ID, app activity, device IDs | Initiated silently on launch via policy reference; no opt-in prompt | **Misaligned** (unnecessary for order fulfilment without consent) |
| **F4:** Advertising & marketing | ReMeal Sdn. Bhd. | Advertising & marketing partners (Policy 3C) | Buyer | Personal data (unspecified scope in Policy 3C) | Permitted by Privacy Policy 3C without granular opt-in control | **Violates Norm** (incompatible recipient and absent consent) |
| **F5:** Credit reporting | ReMeal Sdn. Bhd. | Credit bureaus & alternative scoring agencies (Policy 3C) | Buyer | Personal data (unspecified scope in Policy 3C) | Permitted by Privacy Policy 3C without user choice | **Violates Norm** (unrelated to food purchases; unverified in capture) |

## D. Table 3.2-3: Malaysian PDPA 2010 and Amendment Act 2024 Assessment

| Statutory Principle / Provision | Core Requirement | Empirical Evidence | Ethical & Compliance Assessment |
| :--- | :--- | :--- | :--- |
| **Notice and Choice Principle** (PDPA 2010, s.7) | Inform data subjects of collected data, purposes, third-party recipient classes, and available choices | Privacy Policy 3C lists third-party recipients, but login provides no opt-in toggles or granular consent prompt | Notice is partially provided via policy text, but meaningful user choice is absent |
| **Disclosure Principle** (PDPA 2010, s.8) | Prohibit disclosure of personal data for purposes beyond those notified without user consent | Policy 3C authorizes sharing with advertisers and credit bureaus; Firebase/Sentry fire automatically on launch | Relying on assumed consent from app usage undermines valid authorization |
| **Security Principle** (PDPA 2010, s.9) | Take practical technical steps to protect personal data from loss, misuse, or unauthorized access | Play Data Safety declares *"Data isn't encrypted"*, contradicting passive capture showing TLS on port 443 | Operational TLS is undermined by contradictory public disclosures and absent explicit TLS enforcement |
| **PDPA Amendment Act 2024** (Act A1727) | Extends Security Principle directly to data processors, introduces mandatory breach notification and DPO duties, and raises penalties up to RM1,000,000 / 3 years | Third-party SDKs (Firebase, Sentry) process telemetry and device metadata across borders (e.g., Germany) | Requires strict processor governance, PII scrubbing, and explicit consent gating |

## E. Table 3.2-4: Before-and-After Security & Privacy Redesign

| System Component / Endpoint | Current Implementation (Observed / Declared) | Redesigned Specification |
| :--- | :--- | :--- |
| Transport Policy Configuration | Public Play Store Data Safety declares *"Data isn't encrypted"* | Enforce `cleartextTrafficPermitted="false"` explicitly via `network_security_config.xml` and sync Play Store label |
| `remeal.app` | TLS observed in passive capture, but public disclosure contradicts encryption status | Block all cleartext HTTP at OS level; restrict API client to HTTPS endpoints |
| `m.stripe.com` | Contacted early during app session over TLS | Defer SDK initialization until user enters checkout flow |
| `firebaseinstallations.googleapis.com` | Auto-initialized at app launch without consent | Disable `firebase_analytics_collection_enabled` by default; activate only upon opt-in |
| `o4507535333720064.ingest.de.sentry.io` | Auto-initialized at app launch; routes telemetry to Germany | Disable `io.sentry.auto-init`; enable only after opt-in with PII fields stripped |
| Advertising ID (`AD_ID`) | Google Play Data Safety discloses *"Device or other IDs"* shared with third parties | Disable ad-ID collection by default; request only if user opts into personalised ads |
| `api.shorebird.dev` | Queried at startup for Flutter OTA patches | Maintain HTTPS-only transport and disclose OTA patch policy in release notes |
| Privacy Policy Section 3C | Authorizes sharing with credit bureaus and marketing partners | Remove credit-bureau sharing clause; gate marketing partners behind opt-in dashboard |
| Google Play Data Safety Label | Declares *"Data isn't encrypted"* | Update Play Console declaration to reflect enforced TLS encryption after patch deployment |

## F. References

* Android Developers (n.d.) *Network security configuration*. Available at: https://developer.android.com/privacy-and-security/security-config (Accessed: 2 December 2026).
* Malaysia (2010) *Personal Data Protection Act 2010 (Act 709)*. Kuala Lumpur: Percetakan Nasional Malaysia Berhad.
* Malaysia (2024) *Personal Data Protection (Amendment) Act 2024 (Act A1727)*. Kuala Lumpur: Percetakan Nasional Malaysia Berhad.
* Nissenbaum, H. (2010) *Privacy in Context: Technology, Policy, and the Integrity of Social Life*. Stanford: Stanford University Press.