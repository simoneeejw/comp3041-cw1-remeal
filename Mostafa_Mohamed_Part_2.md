1- Introduction

ReMeal is a Malaysian mobile application developed by ReMeal Sdn. Bhd. and it's available on Android and iOS. It allows cafés, bakeries, restaurants and hotels to sell surplus food at a discount instead of throwing it away. Users pay inside the app then it can come by delivery or self pick up. Although ReMeal is best known for mystery bags but it's a small part of the platform: on the day of our check, the app listed 11 mystery bags compared with 53 desserts and 48 dine-in offers. Its users are mainly budget friendly customers, while its business partners are food vendors looking to recover part of the cost of unsold stock. ReMeal is significant because edible food waste in Malaysia rose from about 5,000 to about 6,000 tonnes per day between 2024 and 2025.

Part 1 identified four issues: missing allergen information, unencrypted data transmission with broad third party sharing, inaccurate documentation, and limited dispute handling. Further investigation has refined this picture. ReMeal works beyond Kuala Lumpur and Selangor, with listings in Putrajaya and Penang, and it offers rider delivery, even though its Terms describe only in-person pick-up (clause 7.2.1).

To test issue 1 I bought pastries mystery bag from Hogan bakery cheras leisure mall using grab express delivery with total 36 RM. The listing named possible items but didn't mention allergens. I asked Does it contain nuts, diary or egg? Through notes to seller and in app chat support. The store called me 10 min after placing the order and he confirmed all three allergens and hr offered a choice of items I can choose from. For Remeal support they replied after 39 minutes and they said let me check with store and asked if I have allergies to any of these items which I said no and told them that the store has already contacted me and they replied with alright. 
The bag arrived stapled shut, so it could not be inspected before the rider left. It contained one chocolate Swiss roll, labelled with an expiry date and storage instructions but no ingredient list or allergen information. The receipt stapled to the outside displayed the customer's full name, email address and phone number
<img width="540" height="1188" alt="WhatsApp Image 2026-11-24 at 10 38 27 AM (2)" src="https://github.com/user-attachments/assets/d329acef-af7b-4331-b1a4-3aef488e450c" />
<img width="540" height="1188" alt="WhatsApp Image 2026-11-24 at 10 38 27 AM (1)" src="https://github.com/user-attachments/assets/f852312b-4fb0-49eb-8979-93028894a8a9" />
<img width="540" height="1188" alt="WhatsApp Image 2026-11-24 at 10 38 27 AM" src="https://github.com/user-attachments/assets/5e99264a-99a3-488e-98ba-358892eee423" />
<img width="540" height="1188" alt="WhatsApp Image 2026-11-24 at 10 38 28 AM" src="https://github.com/user-attachments/assets/6a83ce64-be90-480a-9743-6f6a62bde8f8" />
<img width="540" height="1188" alt="WhatsApp Image 2026-11-24 at 10 38 28 AM (1)" src="https://github.com/user-attachments/assets/f45c7495-5f34-44f7-9898-0104372e5b49" />
<img width="540" height="1188" alt="WhatsApp Image 2026-11-24 at 10 38 29 AM" src="https://github.com/user-attachments/assets/f4dd9e46-9df3-4981-8c9e-203c2d62774a" />
<img width="540" height="1188" alt="WhatsApp Image 2026-11-24 at 10 38 29 AM (2)" src="https://github.com/user-attachments/assets/230ccd55-3df6-454a-9904-30d3ec5f77fb" />
<img width="540" height="1188" alt="WhatsApp Image 2026-11-24 at 10 38 29 AM (1)" src="https://github.com/user-attachments/assets/ce76cff5-008c-4c4b-b176-66ceece2db4d" />
<img width="540" height="1188" alt="WhatsApp Image 2026-11-24 at 10 38 30 AM" src="https://github.com/user-attachments/assets/47e0da76-00c5-4348-9750-5ca4ff7795f9" />
<img width="540" height="1188" alt="WhatsApp Image 2026-11-24 at 10 38 30 AM (1)" src="https://github.com/user-attachments/assets/4a144224-b195-447d-a09d-921ea66943ff" />
<img width="1280" height="960" alt="WhatsApp Image 2026-11-24 at 10 38 31 AM" src="https://github.com/user-attachments/assets/34a5745b-c12e-4697-b225-405dce8c175e" />
<img width="1280" height="960" alt="WhatsApp Image 2026-11-24 at 10 38 31 AM (1)" src="https://github.com/user-attachments/assets/25792e7d-3e53-41a9-9e96-beb1ff9942ea" />

Issue 1 Redesign: Mandatory Allergen Declaration
The problem
ReMeal listings have no allergen field and Terms clause 5.3 states that ReMeal "is not obligated to provide ingredient information or allergen information". Our field audit showed what that when we bought a Pastries Mystery Bag from Hogan Bakery were the listing showed no allergens. When we asked tby sending Notes to Seller the store called us within ten minutes and confirmed it contained nuts, dairy and egg. The package had an expiry date and storage instructions but no allergen label and it was only mentioned in the phone call outside the app. The checkout also was set to "Replace with alternative if available" so even a chosen item can be swapped for one with different allergens.

Answering the business-model objection
Section 4.2 sets out the full response to the objection that surprise contents are part of the business model. Two field findings support it. First one is Hogan Bakery knew all three allergens within minutes so the set of possible allergens is 
knowable even when the exact items are not and the Second one is the "Surprise Me Cake" is marketed "as a fun gift" so the person eating it never saw the listing at all.

Proposed design
Listings cannot be published until the allergen fields are complete. The categories mirror those Malaysia's Ministry of Health already requires on food labels, and "may contain" mirrors its cross contamination statements. For mystery bags the vendor should show every allergen the bag could contain. An empty list is only accepted with an explicit "allergen-free" confirmation so a blank field can never mean "unknown". Declared allergens appear on the listing at checkout and on the printed receipt, and substitutions that would add an allergen trigger a refund instead.


Ethical justification
Clause 1.03 asks engineers to approve software only with "a well-founded belief it is safe" and clause 1.04 requires disclosing "potential danger to the user". A required field turns both into a system rule rather than a matter of vendor goodwill. As Section 4.2 shows both Kantian and rule utilitarian reasoning reject the current design; this redesign is the safeguard both theories call for.

Trade-offs and limits
Vendors may overstarte ticking every allergen to avoid liability which would make the field meaningless. So separating "contains" from "may contain" reduces that but it does not remove this risk. A user side allergen filter like Karma's would require users to share health data which ReMeal's Privacy Policy (section 1D) says it may use to "defend legal claims"; filtering should therefore run on the device only. The design also covers only what vendors know. It cannot guarantee accuracy so the responsibility for correct declarations remains shared between vendor and platform.



# Issue 1 Redesign: Mandatory Allergen Declaration

## The problem

ReMeal listings have no allergen field, and Terms clause 5.3 states that ReMeal "is not obligated to provide ingredient information or allergen information". Our field audit showed this when we bought a Pastries Mystery Bag from Hogan Bakery, where the listing showed no allergens. When we asked by sending Notes to Seller, the store called us within ten minutes and confirmed it contained nuts, dairy and egg. The package had an expiry date and storage instructions but no allergen label, and the allergens were only mentioned in the phone call, outside the app. The checkout was also set to "Replace with alternative if available", so even a chosen item can be swapped for one with different allergens.

## Answering the business-model objection

Section 4.2 sets out the full response to the objection that surprise contents are part of the business model. Two field findings support it. First, Hogan Bakery knew all three allergens within minutes, so the set of possible allergens is knowable even when the exact items are not. Second, the "Surprise Me Cake" is marketed "as a fun gift", so the person eating it never saw the listing at all.

## Proposed design

Listings cannot be published until the allergen fields are complete. The categories mirror those Malaysia's Ministry of Health already requires on food labels, and "may contain" mirrors its cross-contamination statements. For mystery bags, the vendor must declare every allergen the bag could contain. An empty list is only accepted with an explicit "allergen-free" confirmation, so a blank field can never mean "unknown". Declared allergens appear on the listing, at checkout and on the printed receipt, and substitutions that would add an allergen trigger a refund instead.

*Listing 1: Mandatory allergen fields for ReMeal listings (JSON Schema).*

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "ReMealListing",
  "type": "object",
  "required": [
    "listing_type", "contains", "may_contain", "allergen_free_confirmed",
    "consume_by", "storage", "substitution_rule"
  ],
  "properties": {
    "listing_type": { "enum": ["regular_item", "mystery_bag"] },
    "contains": {
      "type": "array",
      "uniqueItems": true,
      "items": { "enum": ["cereals_with_gluten", "nuts_peanut_soy", "fish_and_shellfish", "milk", "egg"] }
    },
    "may_contain": {
      "type": "array",
      "uniqueItems": true,
      "items": { "enum": ["cereals_with_gluten", "nuts_peanut_soy", "fish_and_shellfish", "milk", "egg"] }
    },
    "allergen_free_confirmed": { "type": "boolean" },
    "consume_by": { "type": "string", "format": "date" },
    "storage": { "enum": ["ambient", "chilled", "frozen"] },
    "substitution_rule": { "enum": ["same_or_fewer_allergens_only", "refund_instead"] }
  },
  "if": { "properties": { "contains": { "maxItems": 0 }, "may_contain": { "maxItems": 0 } } },
  "then": { "properties": { "allergen_free_confirmed": { "const": true } } }
}
```

## Ethical justification

Clause 1.03 asks engineers to approve software only with "a well-founded belief it is safe", and clause 1.04 requires disclosing "potential danger to the user". A required field turns both into a system rule rather than a matter of vendor goodwill. As Section 4.2 shows, both Kantian and rule-utilitarian reasoning reject the current design; this redesign is the safeguard both theories call for.

## Trade-offs and limits

Vendors may over-declare, ticking every allergen to avoid liability, which would make the field meaningless. Separating "contains" from "may contain" reduces this risk but does not remove it. A user-side allergen filter like Karma's would require users to share health data, which ReMeal's Privacy Policy (section 1D) says it may use to "defend legal claims"; filtering should therefore run on the device only. The design also covers only what vendors know. It cannot guarantee accuracy, so responsibility for correct declarations remains shared between vendor and platform.
