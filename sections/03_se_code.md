## 3. Analysis of Ethical Issues Using the SE Code of Ethics

### 3.1 Issue 1: Missing Allergen and Freshness Disclosures

**Claim.** ReMeal omits mandatory allergen and freshness fields from merchant listings and defaults checkout to automatic item substitution, breaking **Clauses 1.03** (*"a well-founded belief it is safe"*) and **1.04** (*"disclose to appropriate persons or authorities any actual or potential danger to the user, the public, or the environment"*) of the SE Code (ACM/IEEE-CS, 1999).

**Evidence.** Terms clause 5.3 states that ReMeal *"is not obligated to provide ingredient information or allergen information"*. To test this first-hand, we ordered a RM 36 Pastries Mystery Bag from Hogan Bakery (Cheras Leisure Mall) via Grab Express delivery (`evidence/m1_field_audit/field_audit_photos.md`). The listing named possible items but disclosed no allergens. When we queried nuts, dairy, and egg via Notes to Seller and in-app chat, the store phoned within 10 minutes to confirm all three allergens and offer item choices, whereas ReMeal support replied only after 39 minutes. The bag arrived stapled shut—preventing inspection before the rider left—containing a chocolate Swiss roll labelled with an expiry date and storage guidance but no ingredient or allergen list, while the exterior receipt displayed the buyer's full name, email, and phone number. Checkout also defaulted to *"Replace with alternative if available"*, enabling substitutions that could introduce undeclared allergens.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="../figure/fig-2.2.1.jpg" alt="Figure 3.1a" height="360"><br>
      <sub><b>Figure 3.1a</b> — Mystery-bag store listing with no allergen or preparation-time fields.</sub>
    </td>
    <td align="center" width="50%">
      <img src="../figure/fig-2.2.2.jpg" alt="Figure 3.1b" height="360"><br>
      <sub><b>Figure 3.1b</b> — Terms Section 5.3 disclaiming any obligation to provide allergen information.</sub>
    </td>
  </tr>
</table>

**Reasoning.** Leaving allergen disclosure to ad-hoc vendor free text and manual phone calls fails Clauses 1.03 and 1.04 because safety depends on individual merchant goodwill rather than software safeguards. To remediate this, we designed a mandatory JSON Schema (`figure/figure_issue1_allergen_schema.json`) aligned with Malaysia's Ministry of Health allergen categories (`contains`, `may_contain`, `allergen_free_confirmed`, `consume_by`, `storage`, and `substitution_rule`). Listings cannot publish until completed; empty allergen lists require explicit `allergen_free_confirmed: true` so blank fields never mean "unknown"; and substitutions that introduce new allergens trigger a refund instead.

**Counterpoint.** ReMeal may argue that uncertain contents are inherent to the mystery-bag business model and that strict fields deter vendors or encourage blanket "tick-everything" over-declaration. Two findings rebut this: Hogan Bakery knew all three allergens within minutes (proving the *set* of possible allergens is knowable even when exact items vary), and our competitor benchmark (`evidence/m1_field_audit/competitor_benchmark.md`) shows Karma enforces mandatory vendor allergen fields commercially (Karmalicious AB, n.d.) while Too Good To Go (2024) requires allergen disclosure before pickup confirmation. Research on online food platforms similarly shows that shifting safety burdens solely onto vendors encourages cost-cutting rather than compliance (Dai and Wu, 2023). Moreover, listings like *"Surprise Me Cake"* are marketed *"as a fun gift"*, meaning recipients never view the listing. To protect health data under Privacy Policy §1D, user allergen filtering should run on-device only.

**Verdict.** Clauses 1.03 and 1.04: **Breaks**.

---

### 3.2 Issue 2: Transport Security Disclosures, Third-Party SDKs, and Assumed Consent

**Claim.** ReMeal triggers third-party analytics, crash-reporting, and code-push SDKs automatically on launch without user consent, maintains a public Google Play Data Safety label stating *"Data isn't encrypted"*, and relies on a Privacy Policy reference rather than explicit authorisation. This **partly meets Clause 3.12** and **breaks Clause 3.13** of the SE Code.

**Evidence.** Following Part 1 feedback questioning the ethics of unauthorized APK decompilation, our Part 2 investigation relied strictly on public disclosures and non-invasive passive logging (`evidence/m2_network_logs/PCAPdroid_29_11_22_45_27.csv`, 29 November 2026, 3 minutes 5 seconds, non-root VPN mode without TLS decryption). Across 272 app flows (`evidence/m2_network_logs/network_audit.md`, Table 3.2-1), ReMeal contacted `remeal.app`, `m.stripe.com`, `firebaseinstallations.googleapis.com`, `o4507535333720064.ingest.de.sentry.io` (Germany), and `api.shorebird.dev` exclusively over port 443 (HTTPS/TLS), with zero plaintext HTTP flows observed. Yet ReMeal's public Google Play Data Safety page still declares *"Data isn't encrypted"* and lists *"Device or other IDs"* as shared with third parties (`figure/fig-2.3.5.jpg`), while Privacy Policy §3C permits sharing personal data with *"credit bureaus"*, *"advertising and marketing partners"*, and *"data analytics providers"* (`figure/fig-2.3.6.jpg`). At login, no separate opt-in consent prompt appeared.

**Table 3.2-1: Passive PCAPdroid endpoint summary (272 app flows, 29 November 2026)**

| Destination Host | Flows | Protocol / Port | Observed Startup Behaviour |
| :--- | :---: | :--- | :--- |
| `remeal.app` | 267 | HTTPS / TLS (443) | First-party backend API (encrypted) |
| `m.stripe.com` | 2 | HTTPS (443) | Stripe payment SDK contacted prior to checkout |
| `firebaseinstallations.googleapis.com` | 1 | HTTPS (443) | Firebase Installation ID initialized automatically without consent |
| `o4507535333720064.ingest.de.sentry.io` | 1 | HTTPS (443) | Sentry telemetry sent to Germany at launch without consent |
| `api.shorebird.dev` | 1 | HTTPS (443) | Shorebird Flutter OTA code-push queried at startup |

<table>
  <tr>
    <td align="center" width="50%">
      <img src="../figure/fig-2.3.5.jpg" alt="Figure 3.2a" height="360"><br>
      <sub><b>Figure 3.2a</b> — Public Google Play Data Safety page declaring "Data isn't encrypted".</sub>
    </td>
    <td align="center" width="50%">
      <img src="../figure/fig-2.3.6.jpg" alt="Figure 3.2b" height="360"><br>
      <sub><b>Figure 3.2b</b> — Privacy Policy Section 3C permitting sharing with advertisers and credit bureaus.</sub>
    </td>
  </tr>
</table>

**Reasoning.** Although live traffic used TLS, publishing a contradictory *"Data isn't encrypted"* disclosure while auto-initializing Firebase and Sentry at startup fails to demonstrate robust, verifiable transport and privacy protection under **Clause 3.12** (*"respect the privacy of those who will be affected"*). More critically, **Clause 3.13** requires engineers to use personal data *"only in ways properly authorized"*, echoing weak consent patterns documented in Southeast Asian food-delivery apps (Blancaflor et al., 2024). Under Nissenbaum's (2010) contextual integrity framework (`evidence/m2_network_logs/network_audit.md`, Table 3.2-2), transmitting contact and payment data to `remeal.app` and Stripe fits food-ordering norms, whereas routing device telemetry and personal data to advertising partners or credit bureaus without granular choice violates contextual norms. This aligns with Malaysia's PDPA 2010 Notice and Choice (s.7) and Disclosure (s.8) principles (Malaysia, 2010) and the PDPA (Amendment) Act 2024 (Malaysia, 2024), which extends the Security Principle to data processors and raises penalties to RM 1,000,000 or three years' imprisonment (an engineering-ethics reading, not legal advice).

**Counterpoint.** Analytics and crash reporting are routine for resource-constrained startups, and encrypted payloads prevent us from proving credit bureaus currently receive data. However, a policy link is notice—not authorisation—and shipping an explicit `evidence/m2_network_logs/network_security_config.xml` (`cleartextTrafficPermitted="false"`, per Android Developers, n.d.) plus an opt-in consent gate (`evidence/m2_network_logs/consent_blueprint.md`) imposes minimal engineering cost. While Privacy Policy §3C is drafted by management, engineers decide what SDKs fire on launch.

**Verdict.** Clause 3.12: **Partly Meets**. Clause 3.13: **Breaks**.

---

### 3.3 Issue 3: Inaccurate Documentation and "Roach Motel" Account Deletion

**Claim.** ReMeal pairs zero-friction onboarding with an obscured, misleading account-deletion workflow and contradictory documentation across its app, Terms, and Play Store listing, **partly meeting Clauses 1.06** (*"avoid deception in all statements"*) and **6.07** (*"be accurate in stating the characteristics of software"*).

**Evidence.** Our four-step account-lifecycle audit (`evidence/m3_ui_mockups/2.2.1.jpg`–`2.2.10.png`) documented 1-click Google/Apple or Guest entry with no Terms acceptance checkbox ("consent by action"), followed by an aggressive OTP phone-verification prompt at checkout. In stark contrast, the "Delete Account" button is buried at the bottom of the Profile screen; its confirmation modal states only *"You will no longer be able to login"* without confirming data erasure, while styling "Yes" in the same bright green as "Sign In" (`2.2.6.jpg`). When queried, ReMeal customer support explicitly equated *"Logout"* with *"Delete Account"* (`2.2.7.jpg`). Meanwhile, Terms clause 2.2 still requires emailing a deletion request (whereas clause 14.0 lets ReMeal terminate accounts unilaterally *"for any reason"*), the Play Store listing lacks the external web deletion link mandated by Google Play's User Data policy (Google Play, 2025; `2.2.10.png`), and Privacy Policy claims of an in-app targeted-ads control do not match the app's two default-on notification toggles.

**Reasoning.** Together, these dark patterns create a "Roach Motel" trap—effortless to enter, confusing to exit—violating Clause 1.06's duty against deception and Clause 6.07's requirement for accurate software documentation. Even though an in-app button exists (meaning the app partly meets the clauses better than its email-only Terms imply), hiding erasure outcomes and contradicting store/legal disclosures strips users of informed digital autonomy. Our UI redesign (`evidence/m3_ui_mockups/figure1.png`–`figure3.png`) restores symmetry via: (1) a top-level "Delete account" control beside "Log out", (2) a high-contrast red erasure modal listing every deleted data category (account info, orders, device IDs, and ad data), and (3) an opt-in Privacy & Data dashboard disabling ad personalisation and analytics by default with data-portability export.

![Redesigned Profile, Erasure Modal, and Privacy Dashboard](../evidence/m3_ui_mockups/total.png)

**Counterpoint.** Startup documentation frequently lags behind rapid app updates, so mismatches between Terms 2.2 and the in-app button may reflect administrative oversight rather than intentional deception. Nevertheless, keeping user-facing disclosures and UI controls synchronised remains a core engineering responsibility under Clause 6.07.

**Verdict.** Clauses 1.06 and 6.07: **Partly Meets**.

---

### 3.4 Issue 4: Risk Allocation in Terms and Conditions and the Accountability Gap

**Claim.** ReMeal Terms clauses 6.10, 7.2.2, and 9.2 shift platform-generated risks onto users and vendors without accessible redress, **partly meeting Clauses 1.02** (*"moderate the interests… with the public good"*) and **3.01** (*"significant tradeoffs… available for consideration by the user"*).

**Evidence.** Clause 6.10 limits refunds to cases ReMeal alone deems *"reasonable and justifiable"*; Clause 7.2.2 shifts all deterioration risk onto users via the undefined phrase *"attributable to you"* (allowing ReMeal to blame users even when delayed app notifications or wrong pickup windows cause late collection) and mandates pre-departure inspection—impossible for stapled delivery bags as shown in our Hogan Bakery test; and Clause 9.2 assigns *"all liability"* to users. Figure 4.1 illustrates the current state machine: after payment, the workflow proceeds straight to collection with zero transitions for cancellation, refund, or dispute.

![Current ReMeal order workflow state machine](../figure/fig-4.1.png)

**Reasoning.** Applying Birsch's (2004) five accountability criteria clarifies the "problem of many hands": management authored the terms (**Causation**, **Knowledge**, **Capacity**, **Freedom**, and cost-containing **Intent**), making management the principal accountable party; engineers implement timestamp, notification, and refund logic (**Causation**, **Knowledge**, **Capacity**) and bear a Clause 3.01 duty to surface trade-offs rather than hiding them in legal text; vendors control food handling within their premises. Replacing upfront lock-in with our redesigned workflow (Figure 4.2, modelled on Karma's order-linked photo dispute flow; Karma, n.d.) introduces a 15-minute grace period with held funds, pre-slot full-refund cancellation, and a 24-hour photo-verified dispute ticket with one appeal—converging on an auditable refund state backed by user-visible server logs.

![Redesigned ethical order dispute and refund state machine](../figure/fig-4.2.png)

**Counterpoint.** ReMeal may argue it is merely an intermediary marketplace, that limitation clauses are standard, and that users control their own punctuality. While this justifies holding users responsible for genuine lateness, it cannot justify ReMeal acting as sole opaque arbiter over logs only it controls—especially since Clause 9.2 applies only *"to the extent permitted by law"*.

**Verdict.** Clauses 1.02 and 3.01: **Partly Meets** (partly outside unilateral engineering control).

---

### 3.5 Unified SE Code Evaluation Matrix

Table 3.5-1 consolidates Issues 1–4 using the "point-to-the-words" test against the ACM/IEEE-CS Software Engineering Code (v5.2). Verdicts use a three-point scale: **Meets**, **Partly Meets**, and **Breaks**. No evaluated clause is fully met.

**Table 3.5-1: Unified SE Code evaluation matrix (ACM/IEEE-CS, 1999)**

| Issue | SE Code clause | ReMeal evidence | Verdict | Engineering action |
| :--- | :--- | :--- | :--- | :--- |
| **1. Allergen and freshness information** | **1.03** Approve software only if they have "**a well-founded belief it is safe**" | Listings have no allergen field; Terms 5.3 disclaims obligation. Hogan Bakery mystery bag listed no allergens; nuts, dairy, and egg were confirmed only by phone. | **Breaks** | Enforce schema-validated `contains` and `may_contain` fields, default mystery bags to "may contain", and block publication via CI JSON-schema tests. |
| | **1.04** Disclose "**any actual or potential danger to the user**, the public, or the environment" | Delivered Swiss roll lacked an allergen label; default checkout allowed item substitution with different allergens. | **Breaks** | Display allergens on listings and receipts, mask receipt PII, and restrict substitutions to `same_or_fewer_allergens_only` or refund. |
| **2. Transport disclosures, SDKs, and consent** | **3.12** Develop software that "**respect[s] the privacy** of those who will be affected by that software" | Google Play Data Safety states "Data isn't encrypted", contradicting passive PCAPdroid capture showing TLS on port 443 (`evidence/m2_network_logs/network_audit.md`, Table 3.2-1). | **Partly Meets** | Ship `evidence/m2_network_logs/network_security_config.xml` (`cleartextTrafficPermitted="false"`), correct the Data Safety label, and add a CI lint blocking cleartext HTTP. |
| | **3.13** Use data "**only in ways properly authorized**" | Firebase, Sentry, and Shorebird fire at startup without consent; Privacy Policy 3C permits sharing with credit bureaus and advertisers. | **Breaks** | Gate non-essential SDKs behind runtime opt-in (`evidence/m2_network_logs/consent_blueprint.md`), store timestamped consent records, and narrow Privacy Policy 3C. |
| **3. Inaccurate documentation and dark patterns** | **6.07** "**Be accurate in stating the characteristics of software** on which they work" | Three conflicting deletion routes (Terms 2.2 email, Play Store missing web link, in-app button); promised in-app ad control absent. | **Partly Meets** | Align Terms 2.2, Play Store external web deletion link, and in-app UI; add a release parity checklist. |
| | **1.06** "**Avoid deception in all statements**, particularly public ones" | Deletion dialog states only "You will no longer be able to login"; support equated Logout with Delete Account; marketing toggles default on. | **Partly Meets** | Place "Delete account" beside "Log out", add explicit data-erasure modal (`evidence/m3_ui_mockups/total.png`), and set privacy toggles opt-in. |
| **4. Risk allocation and accountability gap** | **1.02** "**Moderate the interests of** … the employer, the client and **the users with the public good**" | Terms 6.10, 7.2.2, and 9.2 exclude liability and shift inspection/delay risks onto users; refund policy is management-driven. | **Partly Meets** | Authorise rather than capture payment until pickup; implement Figure 4.2 (15-min grace period, pre-slot cancellation, 24-hr photo dispute + appeal). |
| | **3.01** Ensure "significant tradeoffs … **are available for consideration by the user** and the public" | Low-cost-for-all-risk trade-off appears only in legal text; Figure 4.1 flow provides no cancellation or dispute path. | **Partly Meets** | Disclose risk allocation at checkout, define "attributable" delay via user-visible server logs, and record escalated trade-offs in an ADR. |
