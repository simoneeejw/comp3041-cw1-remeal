## 4. Application of Ethical Theories

### 4.1 Why the SE Code Cannot Resolve ReMeal's Core Dilemmas

While the ACM/IEEE-CS Software Engineering Code pinpoints specific failures in ReMeal—such as omitting mandatory allergen fields (Clauses 1.03, 1.04) and firing unconsented telemetry alongside a *"Data isn't encrypted"* Play Store label (Clauses 3.12, 3.13)—it runs out in three distinct ways.

First, the Code exhibits **internal clause conflict**. Clause 1.04 requires engineers to disclose potential dangers to users and the public, yet Clauses 2.05 and 2.09 obligate engineers to protect employer confidentiality and avoid actions adverse to the employer's business interests unless a higher ethical concern overrides them. The Code provides no decision procedure for weighing public health risk against a startup's commercial survival.

Second, ReMeal exposes the **wrong addressee** problem. The SE Code binds engineers, not startup founders or legal counsel. Core failures—including Terms 5.3 (allergen disclaimer), Terms 6.10, 7.2.2, and 9.2 (refund/liability restrictions), and Privacy Policy §3C (credit-bureau and advertiser sharing)—are management policies rather than unilateral coding errors.

Third, the Code is **silent on indirect stakeholders**. Its duties centre on direct users, clients, and employers, offering limited guidance when unlabelled mystery bags endanger non-users—such as an allergic housemate or recipient of a *"Surprise Me Cake"* gift who never sees the app.

---

### 4.2 Comparative Analysis: Mystery-Bag Allergen Omission and Risk-Shifting

To resolve these gaps, we apply **Kantian Deontology** and **Rule Utilitarianism** to ReMeal's central dilemma—including its strongest commercial defence: *that unknown contents are part of the mystery-bag business model, users know this before ordering, and omitting mandatory allergen fields and automated dispute channels keeps merchant onboarding frictionless and surplus food affordable.*

Our Part 2 evidence (Section 3) directly challenges this defence. In our Hogan Bakery delivery test, the listing omitted allergens and the stapled bag prevented pre-departure inspection despite Terms 7.2.2; safety relied solely on store staff phoning voluntarily within 10 minutes while ReMeal support took 39 minutes. Meanwhile, our competitor benchmark (`evidence/m1_field_audit/competitor_benchmark.md`) refutes the claim that safeguards break the business model: Karma mandates vendor allergen fields before publication, and Too Good To Go reserves payment until pickup with allergen disclosure before collection confirmation.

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
