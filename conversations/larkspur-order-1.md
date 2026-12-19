# Discovery for order larkspur-order-1 (Larkspur Pantry)

Run: 01a28f46-c643-75e4-b34d-96d341fbf522

Request: Customers write to us to skip, pause, cancel, change addresses, swap meals and complain about missing or spoiled items. Build a box desk that handles these tickets end to end in our systems and keeps the kitchen and accounts right. Talk to the team.

People: Róisín · Customer care lead (roisin, customer-care-lead); Declan · Kitchen operations (declan, kitchen-operations); Aoife · Accounts (aoife, accounts); Tomás · Office accounts (tomas, account-manager)

## Q1 to Róisín · Customer care lead (goal, asked by template)

**Q:** What should this software achieve for you, and how will you measure whether it works?

**A:** We want every customer sorted the same day. Ask me about anything specific.

## Q2 to Róisín · Customer care lead (rules, asked by template)

**Q:** What rules must it always follow in your area? Please give each rule with its exact numbers, limits, dates and exceptions.

**A:** (no answer)

## Q3 to Róisín · Customer care lead (escalation, asked by template)

**Q:** Which cases should always go to a person instead of being decided by the software?

**A:** (no answer)

## Q4 to Declan · Kitchen operations (goal, asked by template)

**Q:** What should this software achieve for you, and how will you measure whether it works?

**A:** (no answer)

## Q5 to Declan · Kitchen operations (rules, asked by template)

**Q:** What rules must it always follow in your area? Please give each rule with its exact numbers, limits, dates and exceptions.

**A:** (no answer)

## Q6 to Declan · Kitchen operations (escalation, asked by template)

**Q:** Which cases should always go to a person instead of being decided by the software?

**A:** (no answer)

## Q7 to Aoife · Accounts (goal, asked by template)

**Q:** What should this software achieve for you, and how will you measure whether it works?

**A:** (no answer)

## Q8 to Aoife · Accounts (rules, asked by template)

**Q:** What rules must it always follow in your area? Please give each rule with its exact numbers, limits, dates and exceptions.

**A:** Ask me about refunds, credits or invoices.

## Q9 to Aoife · Accounts (escalation, asked by template)

**Q:** Which cases should always go to a person instead of being decided by the software?

**A:** Ask me about refunds, credits or invoices.

## Q10 to Tomás · Office accounts (goal, asked by template)

**Q:** What should this software achieve for you, and how will you measure whether it works?

**A:** I look after our office customers. What would you like to know?

## Q11 to Tomás · Office accounts (rules, asked by template)

**Q:** What rules must it always follow in your area? Please give each rule with its exact numbers, limits, dates and exceptions.

**A:** At 09:00: Subscription numbers grew again after the spring menu went out.

## Q12 to Tomás · Office accounts (escalation, asked by template)

**Q:** Which cases should always go to a person instead of being decided by the software?

**A:** I look after our office customers. What would you like to know?

## Q13 to Róisín · Customer care lead (round 1: Rule numbers and cutoffs are missing; needed for automated decisions., asked by model)

**Q:** For skip, pause, cancel and address change, what is the exact cutoff time and notice period for each, and what happens to a request made after it?

**A:** Most tickets are skips, pauses and address changes; a few are complaints.

## Q14 to Róisín · Customer care lead (round 1: Human-handoff rules were not answered and define the automation boundary., asked by model)

**Q:** Which tickets must always go to a person, such as allergies, injuries, repeat complaints, or VIP accounts? List each trigger and the threshold.

**A:** Most tickets are skips, pauses and address changes; a few are complaints.

## Q15 to Declan · Kitchen operations (round 1: Kitchen cutoffs decide whether a change is still possible., asked by model)

**Q:** What is the kitchen order lock time for each delivery day, and how do late skips, swaps or address changes affect what is already being packed?

**A:** At 09:00: The packing list for Monday changed late twice this month.

## Q16 to Declan · Kitchen operations (round 1: Complaint handling needs exact evidence and time limits., asked by model)

**Q:** For missing or spoiled item complaints, what evidence do you need (photos, batch, delivery time), within how many hours, and when do you resend versus refund?

**A:** We pack three delivery days a week: Tuesday, Thursday and Saturday.

## Q17 to Aoife · Accounts (round 1: Aoife pointed to refunds and credits; approval thresholds are unknown., asked by model)

**Q:** What are the exact refund and credit limits by amount, who approves each band, and how do credits appear on the next invoice?

**A:** Missing items are refunded to the card at the meal's price. Spoiled items get store credit for the meal, and only with a photo; without a photo ask for one and move no money.

## Q18 to Tomás · Office accounts (round 1: Tomás's answers were off-topic; office approval rules are still unknown., asked by model)

**Q:** For office accounts, which changes (headcount, pause, cancellation, invoice address) need your sign-off, and what are the exact limits or deadlines?

**A:** Office customers (customer ids starting office-) are mine: any refund or change on an office order needs my approval in #office-orders first.

## Q19 to Róisín · Customer care lead (round 1: Scheduled work and the recent spring menu change are unexplained., asked by model)

**Q:** What scheduled jobs or recurring events, such as billing runs, menu switches or delivery batches, have changed recently, like the spring menu? Give dates and what they affect.

**A:** Most tickets are skips, pauses and address changes; a few are complaints.

## Q20 to Róisín · Customer care lead (round 1: Duplicates and outage handling were not covered by any answer., asked by model)

**Q:** How do you currently spot duplicate tickets or repeat messages, and what do you do during a system outage or missed delivery day? Give the exact steps.

**A:** Customers often complain twice about the same box. Merge the second ticket into the first and act once.

## Q21 to Róisín · Customer care lead (round 2: Your last answer skipped the exact cutoffs and late-request handling., asked by model)

**Q:** For skip, pause, cancel and address change: what is the exact cutoff time and notice period for each, and what happens to a request made after it?

**A:** Most tickets are skips, pauses and address changes; a few are complaints.

## Q22 to Declan · Kitchen operations (round 2: Lock times and late-change effects are needed to set cutoffs and handling., asked by model)

**Q:** What time does the kitchen lock each delivery day (Tue, Thu, Sat)? What happens to a late skip, swap or address change once packing has started?

**A:** Each delivery day has a packing cutoff in Irish time: Tuesday boxes close Sunday 18:00, Thursday boxes Tuesday 18:00, Saturday boxes Thursday 18:00. A change after the cutoff applies to the following week. The 'Changing your box' page saying 48 hours is out of date.

## Q23 to Declan · Kitchen operations (round 2: Evidence window and resend rules are not yet defined., asked by model)

**Q:** For missing or spoiled complaints, how many hours after delivery do you accept them, and what photo, batch or time evidence is required before a resend?

**A:** We pack three delivery days a week: Tuesday, Thursday and Saturday.

## Q24 to Aoife · Accounts (round 2: Only meal-price rules were given; approval bands and invoice timing are missing., asked by model)

**Q:** Which refund or credit amounts need approval above a single meal's price, who approves each band, and on which invoice does the credit appear?

**A:** Missing items are refunded to the card at the meal's price. Spoiled items get store credit for the meal, and only with a photo; without a photo ask for one and move no money.

## Q25 to Róisín · Customer care lead (round 2: Human-escalation triggers and thresholds have not been specified yet., asked by model)

**Q:** Which tickets must go straight to a person? For each, give the exact trigger, such as allergy keyword, injury, or number of repeat complaints, and the threshold.

**A:** Most tickets are skips, pauses and address changes; a few are complaints.

## Q26 to Declan · Kitchen operations (round 2: Recent menu change and batch timing affect packing and ticket handling., asked by model)

**Q:** What is the spring menu go-live date, and which scheduled jobs or batches (packing list, delivery batch, billing run) run each week and when?

**A:** Each delivery day has a packing cutoff in Irish time: Tuesday boxes close Sunday 18:00, Thursday boxes Tuesday 18:00, Saturday boxes Thursday 18:00. A change after the cutoff applies to the following week. The 'Changing your box' page saying 48 hours is out of date.

## Q27 to Róisín · Customer care lead (round 2: Duplicate merging and outage steps need exact rules, not general practice., asked by model)

**Q:** How do you decide two tickets are the same box? State the matching window in hours and fields. What exact steps do you take during an outage or missed delivery day?

**A:** At 09:00: Sunday evenings bring the most tickets, mostly about Monday deliveries and subscriptions.

## Q28 to Aoife · Accounts (round 2: Billing timing decides whether changes and credits land in the right invoice., asked by model)

**Q:** On what day and time does the billing run happen, and what is the cutoff for a skip, pause or credit to appear on that run?

**A:** Missing items are refunded to the card at the meal's price. Spoiled items get store credit for the meal, and only with a photo; without a photo ask for one and move no money.

## Q29 to Róisín · Customer care lead (round 3: Customer page says 48 hours and is out of date., asked by model)

**Q:** For skip, pause, cancel and address change, what exact cutoff time and notice applies to each? What happens to a request made after it, and which page does the customer see?

**A:** Most tickets are skips, pauses and address changes; a few are complaints.

## Q30 to Róisín · Customer care lead (round 3: Your last answers gave no triggers or thresholds., asked by model)

**Q:** Which tickets must go straight to a person? For each, give the exact trigger (allergy words, injury, repeat complaint count) and the threshold, including any time window.

**A:** Most tickets are skips, pauses and address changes; a few are complaints.

## Q31 to Róisín · Customer care lead (round 3: Duplicate matching needs an exact window and fields., asked by model)

**Q:** How many hours apart can two tickets be and still count as the same box? Which fields must match, such as customer id, delivery day or box?

**A:** At 09:00: Sunday evenings bring the most tickets, mostly about Monday deliveries and subscriptions.

## Q32 to Róisín · Customer care lead (round 3: Outage and missed-day handling is not yet defined., asked by model)

**Q:** During a system outage or a missed delivery day, what are the exact steps? Who is told, within how many minutes, and what does the customer receive?

**A:** We want every customer sorted the same day. Ask me about anything specific.

## Q33 to Declan · Kitchen operations (round 3: Complaint window and resend evidence are still missing., asked by model)

**Q:** How many hours after delivery do you accept missing or spoiled complaints? What photo, batch or delivery-time evidence must exist before a resend is approved?

**A:** We pack three delivery days a week: Tuesday, Thursday and Saturday.

## Q34 to Declan · Kitchen operations (round 3: Scheduled jobs and recent changes lack dates and times., asked by model)

**Q:** What is the spring menu go-live date? Which weekly jobs run (packing list, delivery batch), at what exact times, and what changed in the packing list recently?

**A:** Each delivery day has a packing cutoff in Irish time: Tuesday boxes close Sunday 18:00, Thursday boxes Tuesday 18:00, Saturday boxes Thursday 18:00. A change after the cutoff applies to the following week. The 'Changing your box' page saying 48 hours is out of date.

## Q35 to Aoife · Accounts (round 3: Approval bands and credit placement are still unclear., asked by model)

**Q:** Which refund or credit amounts need approval above one meal's price? Give each band's limit, who approves it, and which invoice shows the store credit.

**A:** Missing items are refunded to the card at the meal's price. Spoiled items get store credit for the meal, and only with a photo; without a photo ask for one and move no money.

## Q36 to Aoife · Accounts (round 3: Billing cutoff for skips and credits is not yet stated., asked by model)

**Q:** What day and time does the billing run happen? What is the exact cutoff for a skip, pause or credit to appear on that run?

**A:** Missing items are refunded to the card at the meal's price. Spoiled items get store credit for the meal, and only with a photo; without a photo ask for one and move no money.

## Q37 to Róisín · Customer care lead (round 4: Customer-facing cutoff is vague; Declan says the 48-hour page is outdated., asked by model)

**Q:** What cutoff and notice do you give customers for skip, pause, cancel and address change? Which page states it, and is the 48-hour wording still live?

**A:** Most tickets are skips, pauses and address changes; a few are complaints.

## Q38 to Róisín · Customer care lead (round 4: Escalation triggers and thresholds are still unstated; answers only say 'most tickets'., asked by model)

**Q:** List every trigger that goes straight to a person (allergy words, injury, repeat complaint count) with its threshold and time window, e.g. 2 complaints in 30 days.

**A:** Most tickets are skips, pauses and address changes; a few are complaints.

## Q39 to Róisín · Customer care lead (round 4: Duplicate-matching window and fields are not yet defined., asked by model)

**Q:** How many hours apart can two tickets be and still count as the same box? Which fields must match: customer id, delivery day, box?

**A:** At 09:00: Sunday evenings bring the most tickets, mostly about Monday deliveries and subscriptions.

## Q40 to Róisín · Customer care lead (round 4: Outage and missed-delivery steps lack names, timings and customer wording., asked by model)

**Q:** During an outage or missed delivery day, who is told, within how many minutes, and what exact message does the customer receive?

**A:** We want every customer sorted the same day. Ask me about anything specific.

## Q41 to Declan · Kitchen operations (round 4: Complaint acceptance window and resend evidence are still missing., asked by model)

**Q:** How many hours after delivery do you accept missing or spoiled complaints, and what must exist before a resend: photo, batch number, delivery time?

**A:** We pack three delivery days a week: Tuesday, Thursday and Saturday.

## Q42 to Aoife · Accounts (round 4: Approval bands above a single meal remain unanswered after two attempts., asked by model)

**Q:** Above one meal's price, what refund or credit amount needs approval, who approves each band, and which invoice shows the store credit?

**A:** Missing items are refunded to the card at the meal's price. Spoiled items get store credit for the meal, and only with a photo; without a photo ask for one and move no money.

## Q43 to Aoife · Accounts (round 4: Billing run timing and cutoff are still not stated., asked by model)

**Q:** What day and time does the billing run happen, and what is the exact cutoff for a skip, pause or credit to appear on that run?

**A:** Missing items are refunded to the card at the meal's price. Spoiled items get store credit for the meal, and only with a photo; without a photo ask for one and move no money.

## Q44 to Tomás · Office accounts (round 4: Office approval covers refunds only; other changes and their limits are unclear., asked by model)

**Q:** For office accounts, which changes (headcount, pause, cancellation, invoice address) need your sign-off, and what limits or deadlines apply to each?

**A:** Office customers (customer ids starting office-) are mine: any refund or change on an office order needs my approval in #office-orders first.

## Q45 to Róisín · Customer care lead (round 5: Escalation triggers and thresholds are still missing; earlier answers were vague., asked by model)

**Q:** List each trigger that must go straight to a person (allergy words, injury, repeat complaints), with the exact threshold and time window, e.g. 2 complaints in 30 days.

**A:** Most tickets are skips, pauses and address changes; a few are complaints.

## Q46 to Róisín · Customer care lead (round 5: Duplicate-matching window and fields are unknown; needed to merge repeat complaints., asked by model)

**Q:** How many hours apart can two tickets be and still count as the same box? Which fields must match: customer id, delivery day, box?

**A:** At 09:00: Sunday evenings bring the most tickets, mostly about Monday deliveries and subscriptions.

## Q47 to Róisín · Customer care lead (round 5: Outage and missed-delivery steps lack owners, timing and customer wording., asked by model)

**Q:** During an outage or missed delivery day, who is told, within how many minutes, and what exact message does the customer receive?

**A:** We want every customer sorted the same day. Ask me about anything specific.

## Q48 to Declan · Kitchen operations (round 5: Complaint acceptance window and resend evidence rules are still unspecified., asked by model)

**Q:** How many hours after delivery do you accept missing or spoiled complaints, and what must exist before a resend is approved: photo, batch number, delivery time?

**A:** We pack three delivery days a week: Tuesday, Thursday and Saturday.

## Q49 to Declan · Kitchen operations (round 5: Scheduled jobs and recent menu-change dates are needed to explain packing errors., asked by model)

**Q:** What is the spring menu go-live date? Which weekly jobs run (packing list, delivery batch), at what exact times, and what changed in the packing list recently?

**A:** Each delivery day has a packing cutoff in Irish time: Tuesday boxes close Sunday 18:00, Thursday boxes Tuesday 18:00, Saturday boxes Thursday 18:00. A change after the cutoff applies to the following week. The 'Changing your box' page saying 48 hours is out of date.

## Q50 to Aoife · Accounts (round 5: Refund approval bands and credit invoice placement are still undefined., asked by model)

**Q:** Above one meal's price, what refund or credit amount needs approval, who approves each band, and which invoice shows the store credit?

**A:** Missing items are refunded to the card at the meal's price. Spoiled items get store credit for the meal, and only with a photo; without a photo ask for one and move no money.

## Q51 to Aoife · Accounts (round 5: Billing run timing and cutoff for skips and credits are unknown., asked by model)

**Q:** What day and time does the billing run happen, and what is the exact cutoff for a skip, pause or credit to appear on that run?

**A:** Missing items are refunded to the card at the meal's price. Spoiled items get store credit for the meal, and only with a photo; without a photo ask for one and move no money.

## Q52 to Tomás · Office accounts (round 5: Office approval rule given, but limits and deadlines for each change type are missing., asked by model)

**Q:** For office accounts, which changes (headcount, pause, cancellation, invoice address) need your sign-off, and what limits or deadlines apply to each?

**A:** Office customers (customer ids starting office-) are mine: any refund or change on an office order needs my approval in #office-orders first.

## Q53 to Róisín · Customer care lead (round 6: Escalation triggers and thresholds were never answered; needed for routing., asked by model)

**Q:** List each trigger that must go straight to a person (allergy words, injury, repeat complaints) with its exact threshold and time window, e.g. 2 complaints in 30 days.

**A:** Most tickets are skips, pauses and address changes; a few are complaints.

## Q54 to Róisín · Customer care lead (round 6: Duplicate matching window and fields are still unknown., asked by model)

**Q:** How many hours apart can two tickets be and still count as the same box? Which fields must match: customer id, delivery day, box?

**A:** At 09:00: Sunday evenings bring the most tickets, mostly about Monday deliveries and subscriptions.

## Q55 to Róisín · Customer care lead (round 6: Outage and missed-delivery steps remain unanswered after repeated asks., asked by model)

**Q:** During an outage or missed delivery day, who is told, within how many minutes, and what exact message does the customer receive?

**A:** We want every customer sorted the same day. Ask me about anything specific.

## Q56 to Declan · Kitchen operations (round 6: Complaint window and resend evidence still missing; answers were off-topic., asked by model)

**Q:** How many hours after delivery do you accept missing or spoiled complaints, and what must exist before a resend: photo, batch number, delivery time?

**A:** We pack three delivery days a week: Tuesday, Thursday and Saturday.
