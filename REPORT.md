# COMP3041 Professional Ethics in Computing — Coursework Part 2 Report

**Group:** Team P  
**Target Software System:** ReMeal (`app.remeal.user`)  
**Module Convenor:** Dr. Nabil El Ioini  
**Submission Date:** 10 December 2026  
**Body Word Count:** 3,882 words *(excluding title block, tables, figures, references, and appendices)*

---

## 1. Introduction

ReMeal (`app.remeal.user`) is a Malaysian mobile marketplace operated by ReMeal Sdn. Bhd. on Android and iOS that enables cafés, bakeries, restaurants, and hotels to sell unsold surplus food at discounted prices rather than discarding it. Users pay in-app and receive orders via self-pickup or rider delivery. Although ReMeal is best known for "mystery bags", our audit found that mystery bags represent a modest share of live inventory—11 mystery bags compared with 53 desserts and 48 dine-in offers on the day of inspection. Operating as a local startup rather than a global delivery giant, ReMeal reports over 70,000 users across Android and iOS on its official website (ReMeal Sdn. Bhd., 2025), while independent Google Play listings show 10,000+ downloads for the consumer app and 500+ downloads for its companion merchant app (*ReMeal Seller*), serving Kuala Lumpur, Selangor, Putrajaya, and Penang. Its social significance lies in addressing Malaysia's growing food-waste problem, where edible food waste rose from roughly 5,000 to 6,000 tonnes per day between 2024 and 2025 (SWCorp Malaysia, 2025).

Part 1 identified four ethical concerns: missing allergen and shelf-life information, permissive data-transmission settings with broad third-party sharing, inaccurate account-deletion documentation, and asymmetric payment and dispute terms. Part 2 builds directly on Part 1 and responds to lecturer feedback in three ways. First, rather than relying on unauthorized APK decompilation, we pivoted strictly to non-invasive, publicly disclosed, and user-observable evidence: a live Klang Valley mystery-bag delivery test (Hogan Bakery, Cheras Leisure Mall), passive on-device traffic logging (PCAPdroid), and full account-lifecycle testing. Second, we benchmarked ReMeal against European surplus-food platforms Too Good To Go (2024) and Karma (Karmalicious AB, 2022) (Appendix A) to test whether safer designs are commercially viable. Third, we mapped all direct and indirect stakeholders and applied normative ethical theories where the ACM/IEEE-CS Software Engineering Code runs out.

---

## 2. Involved Stakeholders

ReMeal's design choices affect five distinct stakeholder groups—including indirect stakeholders who never install or use the application.

1. **Direct Users (Budget-Conscious Students and Consumers):** Direct users bear the sharpest physical, privacy, and financial risks. Missing allergen fields and stapled delivery bags (evidenced by our RM 36 Hogan Bakery Grab Express order, which contained a chocolate Swiss roll with no ingredient or allergen label) expose allergic buyers to severe health harm. Simultaneously, passive PCAPdroid logging ([`evidence/m2_network_logs/PCAPdroid_29_11_22_45_27.csv`](evidence/m2_network_logs/PCAPdroid_29_11_22_45_27.csv)) shows third-party telemetry SDKs (Firebase Installations, Sentry, and Shorebird) firing at startup without consent, while our account-lifecycle audit revealed 1-click signup paired with a misleading "Roach Motel" deletion dialog ([`evidence/m3_ui_mockups/2.2.6.jpg`](evidence/m3_ui_mockups/2.2.6.jpg)) and immediate payment lock-in with no automated cancellation or dispute channel (Figure 4.1).

2. **Operating Company (ReMeal Sdn. Bhd.):** As a domestic startup competing on low-cost surplus recovery, ReMeal benefits commercially from frictionless merchant onboarding, upfront payment capture, and broad liability exclusions (Terms 5.3, 6.10, 7.2.2, and 9.2). However, these same practices create regulatory exposure under Malaysia's Personal Data Protection Act (PDPA) 2010 and 2024 Amendment, Google Play's User Data policy, and long-term reputational risk if food-safety incidents occur.

3. **Software Developers and Maintenance Engineers:** Engineers implement the listing schemas, network security configurations, SDK initialisers, account-deletion flows, and server timestamp logs that enforce—or mitigate—these risks. While commercial deadlines and management-authored Terms constrain their autonomy (Section 3.4), engineers retain direct responsibility under the SE Code to surface safety and privacy trade-offs rather than silently encoding them.

4. **Business Partners and Delivery Workers:** Partner bakeries and cafés rely on ReMeal to recover revenue from unsold stock, yet Terms 5.3 and 7.2.2 place full food-safety liability on vendors without giving them structured allergen fields—forcing conscientious staff, such as Hogan Bakery's team, to phone buyers manually within 10 minutes. Third-party delivery riders (Grab Express), whom ReMeal uses despite Terms 7.2.1 describing only in-person pickup, handle stapled bags that prevent pre-departure inspection and carry exterior receipts displaying unmasked customer PII (full name, email, and phone number).

5. **Indirect Stakeholders (Non-Users):** ReMeal's omissions extend beyond registered buyers. Listings such as the *"Surprise Me Cake"* are explicitly marketed *"as a fun gift"*, meaning allergic housemates, family members, or gift recipients can consume unlabelled surplus food without ever seeing the app listing or Terms. Likewise, bystanders or couriers handling exterior order receipts are exposed to buyers' personal contact details without consent.

**Table 2.1: Stakeholder impact matrix mapped to ReMeal features and first-hand evidence**

| Stakeholder Group | Role | Affecting Feature / Practice | Ethical Impact | First-Hand Evidence |
| :--- | :--- | :--- | :--- | :--- |
| **Direct Users** | Direct | No allergen fields; startup telemetry; "Roach Motel" deletion; upfront payment lock-in | Anaphylaxis/spoilage risk; unconsented tracking; loss of exit autonomy; financial lock-in | Hogan Bakery order ([`evidence/m1_field_audit/field_audit_photos.md`](evidence/m1_field_audit/field_audit_photos.md)), [`evidence/m2_network_logs/PCAPdroid_29_11_22_45_27.csv`](evidence/m2_network_logs/PCAPdroid_29_11_22_45_27.csv), [`evidence/m3_ui_mockups/2.2.6.jpg`](evidence/m3_ui_mockups/2.2.6.jpg), Figure 4.1 |
| **ReMeal Sdn. Bhd.** | Operating Company | Liability disclaimers (Terms 5.3, 6.10, 7.2.2, 9.2); Privacy Policy §3C | Short-term margin protection vs. PDPA 2010/2024, Play Store, and reputational risk | [`figure/fig-2.2.2.jpg`](figure/fig-2.2.2.jpg), [`figure/fig-2.3.6.jpg`](figure/fig-2.3.6.jpg), [`evidence/m3_ui_mockups/2.2.8.jpg`](evidence/m3_ui_mockups/2.2.8.jpg)–`2.2.10.png` |
| **Software Engineers** | Developers | Listing schemas, TLS/SDK config, deletion UI, timestamp logs | Moral tension between startup speed/specs and SE Code public-safety duties | [`evidence/m2_network_logs/network_audit.md`](evidence/m2_network_logs/network_audit.md), Figure 4.1, Birsch analysis (Section 3.4) |
| **Partner Vendors & Grab Riders** | Business Partners / Workers | Vendor liability without allergen UI; rider delivery omitted from Terms 7.2.1; stapled bags | Manual phone workload for staff; riders carry uninspectable bags & unmasked customer PII | Hogan Bakery 10-min phone call & stapled receipt ([`evidence/m1_field_audit/field_audit_photos.md`](evidence/m1_field_audit/field_audit_photos.md)) |
| **Housemates, Family & Gift Recipients** | Indirect (Non-Users) | Unlabelled mystery bags & *"Surprise Me Cake"* marketed *"as a fun gift"*; exterior receipt PII | Severe allergen exposure & PII visibility without ever consenting to app or Terms | Hogan Bakery unlabelled Swiss roll & exterior receipt; *"Surprise Me Cake"* listing |

---

## 3. Analysis of Ethical Issues Using the SE Code of Ethics

### 3.1 Issue 1: Missing Allergen and Freshness Disclosures

**Claim.** ReMeal omits mandatory allergen and freshness fields from merchant listings and defaults checkout to automatic item substitution, breaking **Clauses 1.03** (*"a well-founded belief it is safe"*) and **1.04** (*"disclose to appropriate persons or authorities any actual or potential danger to the user, the public, or the environment"*) of the SE Code (ACM/IEEE-CS, 1999).

**Evidence.** Terms clause 5.3 states that ReMeal *"is not obligated to provide ingredient information or allergen information"*. To test this first-hand, we ordered a RM 36 Pastries Mystery Bag from Hogan Bakery (Cheras Leisure Mall) via Grab Express delivery ([`evidence/m1_field_audit/field_audit_photos.md`](evidence/m1_field_audit/field_audit_photos.md)). The listing named possible items but disclosed no allergens. When we queried nuts, dairy, and egg via Notes to Seller and in-app chat, the store phoned within 10 minutes to confirm all three allergens and offer item choices, whereas ReMeal support replied only after 39 minutes. The bag arrived stapled shut—preventing inspection before the rider left—containing a chocolate Swiss roll labelled with an expiry date and storage guidance but no ingredient or allergen list, while the exterior receipt displayed the buyer's full name, email, and phone number. Checkout also defaulted to *"Replace with alternative if available"*, enabling substitutions that could introduce undeclared allergens.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="figure/fig-2.2.1.jpg" alt="Figure 3.1a" height="360"><br>
      <sub><b>Figure 3.1a</b> — Mystery-bag store listing with no allergen or preparation-time fields.</sub>
    </td>
    <td align="center" width="50%">
      <img src="figure/fig-2.2.2.jpg" alt="Figure 3.1b" height="360"><br>
      <sub><b>Figure 3.1b</b> — Terms Section 5.3 disclaiming any obligation to provide allergen information.</sub>
    </td>
  </tr>
</table>

**Reasoning.** Leaving allergen disclosure to ad-hoc vendor free text and manual phone calls fails Clauses 1.03 and 1.04 because safety depends on individual merchant goodwill rather than software safeguards. To remediate this, we designed a mandatory JSON Schema ([`figure/figure_issue1_allergen_schema.json`](figure/figure_issue1_allergen_schema.json)) aligned with Malaysia's Ministry of Health allergen categories (`contains`, `may_contain`, `allergen_free_confirmed`, `consume_by`, `storage`, and `substitution_rule`). Listings cannot publish until completed; empty allergen lists require explicit `allergen_free_confirmed: true` so blank fields never mean "unknown"; and substitutions that introduce new allergens trigger a refund instead.

**Counterpoint.** ReMeal may argue that uncertain contents are inherent to the mystery-bag business model and that strict fields deter vendors or encourage blanket "tick-everything" over-declaration. Two findings rebut this: Hogan Bakery knew all three allergens within minutes (proving the *set* of possible allergens is knowable even when exact items vary), and our competitor benchmark ([`evidence/m1_field_audit/competitor_benchmark.md`](evidence/m1_field_audit/competitor_benchmark.md)) shows Karma enforces mandatory vendor allergen fields commercially (Karmalicious AB, n.d.) while Too Good To Go (2024) requires allergen disclosure before pickup confirmation. Research on online food platforms similarly shows that shifting safety burdens solely onto vendors encourages cost-cutting rather than compliance (Dai and Wu, 2023). Moreover, listings like *"Surprise Me Cake"* are marketed *"as a fun gift"*, meaning recipients never view the listing. To protect health data under Privacy Policy §1D, user allergen filtering should run on-device only.

**Verdict.** Clauses 1.03 and 1.04: **Breaks**.

---

### 3.2 Issue 2: Transport Security Disclosures, Third-Party SDKs, and Assumed Consent

**Claim.** ReMeal triggers third-party analytics, crash-reporting, and code-push SDKs automatically on launch without user consent, maintains a public Google Play Data Safety label stating *"Data isn't encrypted"*, and relies on a Privacy Policy reference rather than explicit authorisation. This **partly meets Clause 3.12** and **breaks Clause 3.13** of the SE Code.

**Evidence.** Following Part 1 feedback questioning the ethics of unauthorized APK decompilation, our Part 2 investigation relied strictly on public disclosures and non-invasive passive logging ([`evidence/m2_network_logs/PCAPdroid_29_11_22_45_27.csv`](evidence/m2_network_logs/PCAPdroid_29_11_22_45_27.csv), 29 November 2026, 3 minutes 5 seconds, non-root VPN mode without TLS decryption). Across 272 app flows ([`evidence/m2_network_logs/network_audit.md`](evidence/m2_network_logs/network_audit.md), Table 3.2-1), ReMeal contacted `remeal.app`, `m.stripe.com`, `firebaseinstallations.googleapis.com`, `o4507535333720064.ingest.de.sentry.io` (Germany), and `api.shorebird.dev` exclusively over port 443 (HTTPS/TLS), with zero plaintext HTTP flows observed. Yet ReMeal's public Google Play Data Safety page still declares *"Data isn't encrypted"* and lists *"Device or other IDs"* as shared with third parties ([`figure/fig-2.3.5.jpg`](figure/fig-2.3.5.jpg)), while Privacy Policy §3C permits sharing personal data with *"credit bureaus"*, *"advertising and marketing partners"*, and *"data analytics providers"* ([`figure/fig-2.3.6.jpg`](figure/fig-2.3.6.jpg)). At login, no separate opt-in consent prompt appeared.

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
      <img src="figure/fig-2.3.5.jpg" alt="Figure 3.2a" height="360"><br>
      <sub><b>Figure 3.2a</b> — Public Google Play Data Safety page declaring "Data isn't encrypted".</sub>
    </td>
    <td align="center" width="50%">
      <img src="figure/fig-2.3.6.jpg" alt="Figure 3.2b" height="360"><br>
      <sub><b>Figure 3.2b</b> — Privacy Policy Section 3C permitting sharing with advertisers and credit bureaus.</sub>
    </td>
  </tr>
</table>

**Reasoning.** Although live traffic used TLS, publishing a contradictory *"Data isn't encrypted"* disclosure while auto-initializing Firebase and Sentry at startup fails to demonstrate robust, verifiable transport and privacy protection under **Clause 3.12** (*"respect the privacy of those who will be affected"*). More critically, **Clause 3.13** requires engineers to use personal data *"only in ways properly authorized"*, echoing weak consent patterns documented in Southeast Asian food-delivery apps (Blancaflor et al., 2024). Under Nissenbaum's (2010) contextual integrity framework ([`evidence/m2_network_logs/network_audit.md`](evidence/m2_network_logs/network_audit.md), Table 3.2-2), transmitting contact and payment data to `remeal.app` and Stripe fits food-ordering norms, whereas routing device telemetry and personal data to advertising partners or credit bureaus without granular choice violates contextual norms. This aligns with Malaysia's PDPA 2010 Notice and Choice (s.7) and Disclosure (s.8) principles (Malaysia, 2010) and the PDPA (Amendment) Act 2024 (Malaysia, 2024), which extends the Security Principle to data processors and raises penalties to RM 1,000,000 or three years' imprisonment (an engineering-ethics reading, not legal advice).

**Counterpoint.** Analytics and crash reporting are routine for resource-constrained startups, and encrypted payloads prevent us from proving credit bureaus currently receive data. However, a policy link is notice—not authorisation—and shipping an explicit [`evidence/m2_network_logs/network_security_config.xml`](evidence/m2_network_logs/network_security_config.xml) (`cleartextTrafficPermitted="false"`, per Android Developers, n.d.) plus an opt-in consent gate ([`evidence/m2_network_logs/consent_blueprint.md`](evidence/m2_network_logs/consent_blueprint.md)) imposes minimal engineering cost. While Privacy Policy §3C is drafted by management, engineers decide what SDKs fire on launch.

**Verdict.** Clause 3.12: **Partly Meets**. Clause 3.13: **Breaks**.

---

### 3.3 Issue 3: Inaccurate Documentation and "Roach Motel" Account Deletion

**Claim.** ReMeal pairs zero-friction onboarding with an obscured, misleading account-deletion workflow and contradictory documentation across its app, Terms, and Play Store listing, **partly meeting Clauses 1.06** (*"avoid deception in all statements"*) and **6.07** (*"be accurate in stating the characteristics of software"*).

**Evidence.** Our four-step account-lifecycle audit ([`evidence/m3_ui_mockups/2.2.1.jpg`](evidence/m3_ui_mockups/2.2.1.jpg)–`2.2.10.png`) documented 1-click Google/Apple or Guest entry with no Terms acceptance checkbox ("consent by action"), followed by an aggressive OTP phone-verification prompt at checkout. In stark contrast, the "Delete Account" button is buried at the bottom of the Profile screen; its confirmation modal states only *"You will no longer be able to login"* without confirming data erasure, while styling "Yes" in the same bright green as "Sign In" (`2.2.6.jpg`). When queried, ReMeal customer support explicitly equated *"Logout"* with *"Delete Account"* (`2.2.7.jpg`). Meanwhile, Terms clause 2.2 still requires emailing a deletion request (whereas clause 14.0 lets ReMeal terminate accounts unilaterally *"for any reason"*), the Play Store listing lacks the external web deletion link mandated by Google Play's User Data policy (Google Play, 2025; `2.2.10.png`), and Privacy Policy claims of an in-app targeted-ads control do not match the app's two default-on notification toggles.

**Reasoning.** Together, these dark patterns create a "Roach Motel" trap—effortless to enter, confusing to exit—violating Clause 1.06's duty against deception and Clause 6.07's requirement for accurate software documentation. Even though an in-app button exists (meaning the app partly meets the clauses better than its email-only Terms imply), hiding erasure outcomes and contradicting store/legal disclosures strips users of informed digital autonomy. Our UI redesign ([`evidence/m3_ui_mockups/figure1.png`](evidence/m3_ui_mockups/figure1.png)–`figure3.png`) restores symmetry via: (1) a top-level "Delete account" control beside "Log out", (2) a high-contrast red erasure modal listing every deleted data category (account info, orders, device IDs, and ad data), and (3) an opt-in Privacy & Data dashboard disabling ad personalisation and analytics by default with data-portability export.

![Redesigned Profile, Erasure Modal, and Privacy Dashboard](evidence/m3_ui_mockups/total.png)

**Counterpoint.** Startup documentation frequently lags behind rapid app updates, so mismatches between Terms 2.2 and the in-app button may reflect administrative oversight rather than intentional deception. Nevertheless, keeping user-facing disclosures and UI controls synchronised remains a core engineering responsibility under Clause 6.07.

**Verdict.** Clauses 1.06 and 6.07: **Partly Meets**.

---

### 3.4 Issue 4: Risk Allocation in Terms and Conditions and the Accountability Gap

**Claim.** ReMeal Terms clauses 6.10, 7.2.2, and 9.2 shift platform-generated risks onto users and vendors without accessible redress, **partly meeting Clauses 1.02** (*"moderate the interests… with the public good"*) and **3.01** (*"significant tradeoffs… available for consideration by the user"*).

**Evidence.** Clause 6.10 limits refunds to cases ReMeal alone deems *"reasonable and justifiable"*; Clause 7.2.2 shifts all deterioration risk onto users via the undefined phrase *"attributable to you"* (allowing ReMeal to blame users even when delayed app notifications or wrong pickup windows cause late collection) and mandates pre-departure inspection—impossible for stapled delivery bags as shown in our Hogan Bakery test; and Clause 9.2 assigns *"all liability"* to users. Figure 4.1 illustrates the current state machine: after payment, the workflow proceeds straight to collection with zero transitions for cancellation, refund, or dispute.

![Current ReMeal order workflow state machine](figure/fig-4.1.png)

**Reasoning.** Applying Birsch's (2004) five accountability criteria clarifies the "problem of many hands": management authored the terms (**Causation**, **Knowledge**, **Capacity**, **Freedom**, and cost-containing **Intent**), making management the principal accountable party; engineers implement timestamp, notification, and refund logic (**Causation**, **Knowledge**, **Capacity**) and bear a Clause 3.01 duty to surface trade-offs rather than hiding them in legal text; vendors control food handling within their premises. Replacing upfront lock-in with our redesigned workflow (Figure 4.2, modelled on Karma's order-linked photo dispute flow; Karma, n.d.) introduces a 15-minute grace period with held funds, pre-slot full-refund cancellation, and a 24-hour photo-verified dispute ticket with one appeal—converging on an auditable refund state backed by user-visible server logs.

![Redesigned ethical order dispute and refund state machine](figure/fig-4.2.png)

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
| **2. Transport disclosures, SDKs, and consent** | **3.12** Develop software that "**respect[s] the privacy** of those who will be affected by that software" | Google Play Data Safety states "Data isn't encrypted", contradicting passive PCAPdroid capture showing TLS on port 443 ([`evidence/m2_network_logs/network_audit.md`](evidence/m2_network_logs/network_audit.md), Table 3.2-1). | **Partly Meets** | Ship [`evidence/m2_network_logs/network_security_config.xml`](evidence/m2_network_logs/network_security_config.xml) (`cleartextTrafficPermitted="false"`), correct the Data Safety label, and add a CI lint blocking cleartext HTTP. |
| | **3.13** Use data "**only in ways properly authorized**" | Firebase, Sentry, and Shorebird fire at startup without consent; Privacy Policy 3C permits sharing with credit bureaus and advertisers. | **Breaks** | Gate non-essential SDKs behind runtime opt-in ([`evidence/m2_network_logs/consent_blueprint.md`](evidence/m2_network_logs/consent_blueprint.md)), store timestamped consent records, and narrow Privacy Policy 3C. |
| **3. Inaccurate documentation and dark patterns** | **6.07** "**Be accurate in stating the characteristics of software** on which they work" | Three conflicting deletion routes (Terms 2.2 email, Play Store missing web link, in-app button); promised in-app ad control absent. | **Partly Meets** | Align Terms 2.2, Play Store external web deletion link, and in-app UI; add a release parity checklist. |
| | **1.06** "**Avoid deception in all statements**, particularly public ones" | Deletion dialog states only "You will no longer be able to login"; support equated Logout with Delete Account; marketing toggles default on. | **Partly Meets** | Place "Delete account" beside "Log out", add explicit data-erasure modal ([`evidence/m3_ui_mockups/total.png`](evidence/m3_ui_mockups/total.png)), and set privacy toggles opt-in. |
| **4. Risk allocation and accountability gap** | **1.02** "**Moderate the interests of** … the employer, the client and **the users with the public good**" | Terms 6.10, 7.2.2, and 9.2 exclude liability and shift inspection/delay risks onto users; refund policy is management-driven. | **Partly Meets** | Authorise rather than capture payment until pickup; implement Figure 4.2 (15-min grace period, pre-slot cancellation, 24-hr photo dispute + appeal). |
| | **3.01** Ensure "significant tradeoffs … **are available for consideration by the user** and the public" | Low-cost-for-all-risk trade-off appears only in legal text; Figure 4.1 flow provides no cancellation or dispute path. | **Partly Meets** | Disclose risk allocation at checkout, define "attributable" delay via user-visible server logs, and record escalated trade-offs in an ADR. |

---

## 4. Application of Ethical Theories

### 4.1 Why the SE Code Cannot Resolve ReMeal's Core Dilemmas

While the ACM/IEEE-CS Software Engineering Code pinpoints specific failures in ReMeal—such as omitting mandatory allergen fields (Clauses 1.03, 1.04) and firing unconsented telemetry alongside a *"Data isn't encrypted"* Play Store label (Clauses 3.12, 3.13)—it runs out in three distinct ways.

First, the Code exhibits **internal clause conflict**. Clause 1.04 requires engineers to disclose potential dangers to users and the public, yet Clauses 2.05 and 2.09 obligate engineers to protect employer confidentiality and avoid actions adverse to the employer's business interests unless a higher ethical concern overrides them. The Code provides no decision procedure for weighing public health risk against a startup's commercial survival.

Second, ReMeal exposes the **wrong addressee** problem. The SE Code binds engineers, not startup founders or legal counsel. Core failures—including Terms 5.3 (allergen disclaimer), Terms 6.10, 7.2.2, and 9.2 (refund/liability restrictions), and Privacy Policy §3C (credit-bureau and advertiser sharing)—are management policies rather than unilateral coding errors.

Third, the Code is **silent on indirect stakeholders**. Its duties centre on direct users, clients, and employers, offering limited guidance when unlabelled mystery bags endanger non-users—such as an allergic housemate or recipient of a *"Surprise Me Cake"* gift who never sees the app.

---

### 4.2 Comparative Analysis: Mystery-Bag Allergen Omission and Risk-Shifting

To resolve these gaps, we apply **Kantian Deontology** and **Rule Utilitarianism** to ReMeal's central dilemma—including its strongest commercial defence: *that unknown contents are part of the mystery-bag business model, users know this before ordering, and omitting mandatory allergen fields and automated dispute channels keeps merchant onboarding frictionless and surplus food affordable.*

Our Part 2 evidence (Section 3) directly challenges this defence. In our Hogan Bakery delivery test, the listing omitted allergens and the stapled bag prevented pre-departure inspection despite Terms 7.2.2; safety relied solely on store staff phoning voluntarily within 10 minutes while ReMeal support took 39 minutes. Meanwhile, our competitor benchmark ([`evidence/m1_field_audit/competitor_benchmark.md`](evidence/m1_field_audit/competitor_benchmark.md)) refutes the claim that safeguards break the business model: Karma mandates vendor allergen fields before publication, and Too Good To Go reserves payment until pickup with allergen disclosure before collection confirmation.

#### Kantian Deontology
Kantian deontology evaluates moral duty and universalizability rather than commercial outcomes. Under the Universal Law formulation, if every surplus-food platform omitted allergen disclosures, enforced "consent by action" signups, and disclaimed all liability (Terms 5.3, 9.2), consumers could never rationally trust digital food marketplaces, collapsing the institution of online food commerce into a contradiction. Under the Respect for Persons formulation, the "users knew it was a mystery bag" defence fails because agreeing to surprise *variety* is not informed consent to undisclosed *medical harm*. Charging users upfront for stapled bags they cannot inspect, shifting risk via undefined "attributable to you" clauses, exposing non-consenting gift recipients, and obscuring account deletion treats budget-conscious buyers merely as a means to clear inventory and harvest data. Hogan Bakery's voluntary phone call does not redeem ReMeal's architecture: Kantian duty judges the maxim embedded in the system, not fortunate exceptions. Omitting allergen fields, consent, and redress is therefore categorically impermissible regardless of food-waste savings.

#### Rule Utilitarianism
Rule Utilitarianism evaluates which general engineering rule maximises long-term net social welfare. Even though discounted surplus meals help curb Malaysia's 5,000–6,000 tonnes of daily edible food waste (SWCorp Malaysia, 2025), a permissive rule allowing voluntary free-text and blanket disclaimers fails the utility test. Empirical studies show voluntary disclosure leaves most online menus without allergen warnings (Vicentini et al., 2026; Nahle, Thaivalappil and Young, 2025) and exposes consumers to unsafe near-expiry food (Mossenson et al., 2024). Manual vendor phone calls do not scale; a single missed call risking severe anaphylaxis imposes catastrophic harm that outweighs minor onboarding convenience, while opaque refunds erode long-term trust (Lee, Shin and Ham, 2026). Conversely, Karma and Too Good To Go prove that mandating structured allergen tags, "may contain" defaults, reserved-until-pickup payment, and photo-verified disputes preserves the surplus-food model while adding seconds to merchant workflows and preventing severe harm (cf. Zhao and Li, 2025).

#### Comparative Insight: Convergence and Divergence
Both theories converge in rejecting ReMeal's current design, establishing that public safety overrides employer loyalty (resolving the Clause 1.04 vs. 2.09 clash) and that legal disclaimers do not excuse ethical negligence. However, they diverge on **acceptable uncertainty**. A strict Kantian rejects any mystery-bag workflow that prevents fully informed consent about exact ingredients, whereas Rule Utilitarianism permits *regulated* mystery bags—preserving environmental and affordability benefits—provided mandatory allergen flags, "may contain" defaults, and accessible redress reduce expected harm to a negligible level.

| Analytical Lens | Verdict on ReMeal | Core Justification | Key Insight Added |
| :--- | :--- | :--- | :--- |
| **SE Code (v5.2)** | Breaks 1.03, 1.04, 3.13; partly meets 1.02, 1.06, 3.01, 3.12, 6.07 | Targets concrete engineering choices (missing fields, SDK auto-init, locked checkout) | Runs out on management policies (wrong addressee), 1.04 vs. 2.09 clash, and indirect victims |
| **Kantian Deontology** | Categorically Impermissible | Violates universalizability; surprise variety is not informed consent to medical harm | Establishes non-negotiable rights to safety disclosure and honesty regardless of commercial goals |
| **Rule Utilitarianism** | Net Harmful | Severe anaphylaxis/spoilage risk outweighs minor vendor onboarding convenience | Justifies *regulated* mystery bags (mandatory allergen tags + redress) balancing food-waste benefits with safety |

---

## 5. Critical Reflection

Applying both the ACM/IEEE-CS Software Engineering Code and broader normative theories reshaped how we view ReMeal's ethical failures. In Part 1, we treated missing allergen fields, unencrypted-data notices, and opaque deletion buttons mainly as isolated compliance defects. Testing the SE Code alongside Kantian Deontology and Rule Utilitarianism against our Part 2 evidence showed that software ethics is rarely a binary checklist; it involves structural tensions between competing duties, institutional power, and real-world trade-offs.

Equally important, Part 1 feedback forced us to confront **our own ethical boundaries as auditors**. In Part 1, we decompiled ReMeal's APK without vendor authorization. Re-examining that decision through the SE Code (property and authorization boundaries under Clauses 2.02 and 2.03) and Kantian universalizability showed that good investigative intentions do not justify bypassing Terms of Service or reverse-engineering proprietary binaries without permission. In Part 2, we therefore pivoted strictly to **non-invasive, publicly disclosed, and user-observable evidence**: Google Play's Data Safety label, Privacy Policy §3C, passive on-device connection logging ([`evidence/m2_network_logs/PCAPdroid_29_11_22_45_27.csv`](evidence/m2_network_logs/PCAPdroid_29_11_22_45_27.csv), without active interception or payload decryption), and a real customer order. Ethical accountability applies to the *investigator* as much as to the *developer*.

Three framework conflicts proved especially instructive. First, within the SE Code, **Clause 1.04** (public safety disclosure) clashed directly with **Clauses 2.05/2.09** (employer confidentiality and loyalty). When passive logging showed ReMeal's live endpoints using TLS on port 443, a narrow reading might have dismissed Issue 2; yet Kantian autonomy and Clauses 3.12/3.13 revealed that firing Firebase and Sentry automatically without consent—while publishing a contradictory *"Data isn't encrypted"* label and claiming credit-bureau sharing rights—still violates informed consent.

Second, **Kantian Deontology and Rule Utilitarianism diverged** on whether mystery bags are salvageable at all. Strict Kantianism condemns withholding exact ingredients before payment (underscored by our stapled Hogan Bakery bag), whereas Rule Utilitarianism weighs Malaysia's 5,000–6,000 tonnes of daily food waste. Benchmarking Karma and Too Good To Go bridged this divide: the ethical failure is not surplus recovery itself, but omitting low-friction safeguards.

Finally, the **"wrong addressee" problem** clarified our professional responsibilities as future engineers. While ReMeal's management authored Terms 5.3, 6.10, 7.2.2, and 9.2 (Birsch's Capacity and Freedom criteria, Section 3.4), commercial pressure does not erase engineering agency. Engineers still shape schemas, privacy defaults, security configurations, and audit logs. Upholding Clause 3.01 requires rejecting passive "spec-following": documenting trade-offs transparently, escalating systemic risks, and making ethical behaviour the architectural default.

---

## 6. Recommendations for Improving Ethical Standing

To move ReMeal from reactive legal disclaimers to defensible ethical engineering, we propose four recommendations grounded in our **Kantian**, **Rule Utilitarian**, and **SE Code** analysis, paired with agile governance gates for startup engineering teams.

### 6.1 Grounded Engineering and Policy Recommendations

1. **Enforce Mandatory Allergen Schemas and Delivery-Safe Packaging (Issue 1):**
   Adopt our JSON Schema ([`figure/figure_issue1_allergen_schema.json`](figure/figure_issue1_allergen_schema.json)) requiring `contains`, `may_contain`, `allergen_free_confirmed`, `consume_by`, `storage`, and `substitution_rule` before any listing publishes, paired with on-device allergen filtering (protecting health data under Privacy Policy §1D). For rider deliveries, vendors must attach allergen labels and mask customer email and phone numbers on exterior receipts. *Grounding:* Satisfies **Kantian** informed consent (including for indirect gift recipients) and **Rule Utilitarian** harm prevention (SE Code Clauses 1.03, 1.04) while preserving food-waste reduction.

2. **Harden Transport Security and Gate Third-Party SDKs Behind Opt-In Consent (Issue 2):**
   Deploy our [`evidence/m2_network_logs/network_security_config.xml`](evidence/m2_network_logs/network_security_config.xml) (`cleartextTrafficPermitted="false"`), update the Google Play Data Safety label to match observed TLS behaviour, and implement our runtime opt-in architecture ([`evidence/m2_network_logs/consent_blueprint.md`](evidence/m2_network_logs/consent_blueprint.md)) so Firebase Analytics, Sentry (with PII scrubbed), and advertising IDs remain disabled until explicit user consent is logged. Narrow Privacy Policy §3C to remove credit-bureau sharing. *Grounding:* Upholds **Kantian** user autonomy and Nissenbaum's contextual integrity (Clauses 3.12, 3.13; PDPA 2010/2024) while minimising systemic privacy harm under **Rule Utilitarianism**.

3. **Restore Symmetrical Account Deletion and Documentation Parity (Issue 3):**
   Implement our redesigned account lifecycle ([`evidence/m3_ui_mockups/total.png`](evidence/m3_ui_mockups/total.png)): an explicit Terms checkbox at signup, a top-level "Delete account" button beside "Log out", a high-contrast erasure modal listing every deleted data category, an external web deletion link complying with Google Play policy, updated Terms 2.2, and support training so logout is never equated with deletion. *Grounding:* Eliminates "Roach Motel" deception, fulfilling **Kantian** honesty and universalizability (Clauses 1.06, 6.07).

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
| [`evidence/m2_network_logs/network_security_config.xml`](evidence/m2_network_logs/network_security_config.xml), Play Store sync & opt-in SDKs | Issue 2 (Security & Privacy) | Kantian autonomy & contextual integrity; Rule Utilitarian privacy | 3.12, 3.13 | Release lint blocking cleartext HTTP & SDK opt-in check |
| 1-click deletion, erasure modal, web link & Terms 2.2 sync | Issue 3 (Dark Patterns & Docs) | Kantian non-deception & universalizability | 1.06, 6.07 | Release parity checklist (UI vs. T&Cs vs. Play Store) |
| Reserved payment, Figure 4.2 dispute flow & visible delay logs | Issue 4 (Accountability & Disputes) | Rule Utilitarian remedial trust; Kantian fair dealing | 1.02, 3.01 | Automated state-machine test & ADR risk-escalation log |

---

# References

ACM/IEEE-CS Joint Task Force on Software Engineering Ethics and Professional Practices (1999) *Software Engineering Code of Ethics and Professional Practice (Version 5.2)*. Available at: https://www.acm.org/code-of-ethics (Accessed: 30 November 2026).

Android Developers (n.d.) *Network security configuration*. Available at: https://developer.android.com/privacy-and-security/security-config (Accessed: 2 December 2026).

Birsch, D. (2004) ‘Moral responsibility for harm caused by computer system failures’, *Ethics and Information Technology*, 6(4), pp. 233–245.

Blancaflor, E., Delfin, I.Z.L., Molate, A., Penafiel, A.I., Villaluz, A. and Balan, A.K. (2024) ‘Ethical use of geolocation data: Privacy concerns in food delivery applications in the Philippines’, in *Proceedings of the 2024 7th International Conference on Information Management and Management Science (IMMS 2024)*. New York: ACM, pp. 346–353. doi:10.1145/3695652.3695683.

Dai, X. and Wu, L. (2023) ‘The impact of capitalist profit-seeking behavior by online food delivery platforms on food safety risks and government regulation strategies’, *Humanities and Social Sciences Communications*, 10, 126. doi:10.1057/s41599-023-01618-w.

Google Play (2025) *User Data – Play Console Help (Account Deletion Requirements)*. Available at: https://support.google.com/googleplay/android-developer/answer/10787469 (Accessed: 30 November 2026).

Karma (n.d.) *Report missing, incorrect or unsafe food*. Support Centre. Available at: https://support.karma.life/articles/report-missing-incorrect-unsafe-food (Accessed: 30 November 2026).

Karmalicious AB (2022) *Terms of Service for Users*. Available at: https://webflow.karma.life/legal/tos-users-en (Accessed: 30 November 2026).

Karmalicious AB (n.d.) *Terms of Service for Merchants*. Available at: https://karma.life/tos-merchants (Accessed: 30 November 2026).

Lee, H., Shin, Y. and Ham, S. (2026) ‘Consumer risk perceptions and remedial trust in the food delivery era’, *Discover Food*, 6, 260. doi:10.1007/s44187-026-00987-w.

Malaysia (2010) *Personal Data Protection Act 2010 (Act 709)*. Kuala Lumpur: Percetakan Nasional Malaysia Berhad.

Malaysia (2024) *Personal Data Protection (Amendment) Act 2024 (Act A1727)*. Kuala Lumpur: Percetakan Nasional Malaysia Berhad.

Mossenson, S., Giglia, R., Pulker, C.E., Chester, M., McStay, C. and Pollard, C.M. (2024) ‘Evidence for initiating food safety policy: An assessment of the quality and safety of donated food at an Australian food bank’, *Food Policy*, 123, 102589.

Nahle, R., Thaivalappil, A. and Young, I. (2025) ‘Food allergy labeling and disclosure practices on restaurants’ online menus in Toronto, Canada’, *Journal of Food Protection*, 88(7), 100533. doi:10.1016/j.jfp.2025.100533.

Nissenbaum, H. (2010) *Privacy in Context: Technology, Policy, and the Integrity of Social Life*. Stanford: Stanford University Press.

ReMeal Sdn. Bhd. (2025) *Terms and Conditions & Privacy Policy*. Available at: https://remeal.app (Accessed: 30 November 2026).

SWCorp Malaysia (2025) *Solid Waste Management and Public Cleansing Corporation: National Edible Food Waste Data (2024–2025)*. Putrajaya: Ministry of Housing and Local Government (KPKT).

Too Good To Go (2024) *Terms and Conditions*. Available at: https://www.toogoodtogo.com/en-gb/legal/terms-and-conditions-using-the-app (Accessed: 30 November 2026).

Vicentini, M.S., Freiria, C.N., Estigarribia, M.N., Cardoso, G.B., Vargas, F.M., Stedefeldt, E., Zanin, L.M., Medeiros, C.O., Ginani, V.C., Rolim, P.M., Rocha, T.E.S., Ferris, I.M., Soon-Sinclair, J.M., Winnall, L.M. and da Cunha, D.T. (2026) ‘Food hypersensitivity communication across physical and online foodservice menus in Brazil: Fragmented regulation and consumer experiences in a mixed-methods study’, *Food Control*, 193, 112628. doi:10.1016/j.foodcont.2026.112628.

Zhao, Z. and Li, S. (2025) ‘The impacts of data privacy regulations on food-delivery platforms’, *Transportation Research Part C: Emerging Technologies*, 181, 105364. doi:10.1016/j.trc.2025.105364.

---

## Appendices & Supporting Evidence

* **Appendix A — Competitor Benchmark (Too Good To Go vs. Karma vs. ReMeal):** [`evidence/m1_field_audit/competitor_benchmark.md`](evidence/m1_field_audit/competitor_benchmark.md)
* **Appendix B — Issue 1 Mandatory Allergen JSON Schema & Field Audit Photos:** [`figure/figure_issue1_allergen_schema.json`](figure/figure_issue1_allergen_schema.json) and [`evidence/m1_field_audit/field_audit_photos.md`](evidence/m1_field_audit/field_audit_photos.md)
* **Appendix C — Issue 2 Passive Network Audit Tables, Raw Capture, XML Fix & Opt-In Consent Blueprint:** [`evidence/m2_network_logs/network_audit.md`](evidence/m2_network_logs/network_audit.md), [`evidence/m2_network_logs/PCAPdroid_29_11_22_45_27.csv`](evidence/m2_network_logs/PCAPdroid_29_11_22_45_27.csv), [`evidence/m2_network_logs/network_security_config.xml`](evidence/m2_network_logs/network_security_config.xml), and [`evidence/m2_network_logs/consent_blueprint.md`](evidence/m2_network_logs/consent_blueprint.md)
* **Appendix D — Issue 3 Account Lifecycle Audit Screenshots & Redesigned UI Mockups:** [`evidence/m3_ui_mockups/`](evidence/m3_ui_mockups/)
* **Appendix E — Issue 4 Order Dispute & Refund State Machine Diagrams:** [`figure/fig-4.1.png`](figure/fig-4.1.png) and [`figure/fig-4.2.png`](figure/fig-4.2.png)
