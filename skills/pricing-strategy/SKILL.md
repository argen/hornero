---
name: pricing-strategy
description: "Turns ad-hoc quotes into a price book for a sales-led B2B product: one list price per value unit, a ladder of earned discounts each paid for by a customer give, a hard floor, penetration deals with a written step-up date, and an ROI gate every quote must pass. Use when deals are being priced one at a time, discounts have no rules, or signed contracts are not comparable. For choosing the pricing method or unit price from scratch use finance-based-pricing-advisor."
intent: |
  Gives a founder, PM or commercial lead a written pricing policy that a
  second person could apply to the next deal and reach the same quote.
  Starts from what has already been signed (the precedent register),
  normalises every price to one value unit, then sets list, earned
  discounts, stacking cap, floor, penetration rules and the ROI gate.
  The output is a one-page price book plus a deal test, with the trade-off
  of each rule named.
type: interactive
theme: finance
best_for:
  - Early sales-led B2B companies whose first five to fifteen contracts were each priced differently
  - Writing a discount policy so sales can quote without the founder in the room
  - Deciding whether a low early price is deliberate penetration or accidental under-pricing
  - Comparing signed deals that use different units (per site, per seat, per device, flat fee)
scenarios:
  - "Every customer pays something different and we can't explain why; write us a price book"
  - "We gave our first big logo a very low price; how do we make sure it steps up?"
  - "Sales wants a discount policy: what can they give without asking, and what must they get back?"
  - "Sales keeps discounting to close; what should each discount cost the customer?"
estimated_time: "60-90 minutes"
---

# Pricing strategy

## Purpose

Produce a pricing policy that makes every quote explainable: the same list price for every
customer, discounts that are earned rather than negotiated away, a floor nobody crosses, and a
value test that stops a deal the customer cannot justify.

Early B2B companies rarely lack a price. They lack a *policy*. The first contracts are priced one
at a time, under pressure, by whoever was in the room. Six months later the company has five
customers on five structures, in different units, and cannot say which ones were deliberate.
Simon calls price the most powerful profit lever; in a young sales-led company it is also the
least managed one, and the mismanagement shows up as unexplained variance between contracts, not
as one wrong number.

This skill works at the level of the price book and the discount policy. It assumes the value
metric and the rough price range already exist (or uses what has been signed as the evidence for
them). It does not re-derive the unit price from cost-plus, value or willingness-to-pay methods;
that is [`finance-based-pricing-advisor`](../finance-based-pricing-advisor/SKILL.md). It does not
run the negotiation of a specific contract; that is
[`contract-negotiation`](../contract-negotiation/SKILL.md), which consumes this skill's floor and
give-get ladder.

## Key Concepts

### The precedent register

Every signed contract is a public price, whether or not it is published. Customers talk, peer
customers compare, and procurement teams ask for "the same terms as our sister site". Before
setting policy, list every signed deal with its unit, recurring fee, one-off fees, term, notice,
step-ups and any outcome-linked tier, then **normalise to one value unit**. A per-site fee and a
per-device fee are not comparable until divided out. Misreading the unit of one precedent is the
most common way a pricing review reaches the wrong conclusion.

### One list price, earned discounts

Marn & Rosiello's pocket-price waterfall shows how list price erodes through discounts and
concessions before it reaches the bank; Nagle, Hogan & Zale treat price policy (who gets which
discount, and why) as a discipline of its own. The shared point: the list price matters less than
the policy that governs what customers actually pay. Two designs are common:

- **Low list, little discounting.** Simple, but leaves nothing to trade. Every concession in a
  negotiation then comes out of margin with nothing gained in return.
- **Firm list, earned discounts.** List sits where the value case supports it; discounts exist,
  but each one is bought with a customer *give* that is worth something to the seller.

The second design is the default here. Typical gives in B2B: a committed rollout schedule, a
longer minimum term, annual prepayment, volume beyond a threshold, a public case study or
reference, early access to data for product development. Each discount names its give, its size,
and whether it stacks.

### Stacking cap and the floor

Discounts compound faster than people expect. State whether they **compound** (applied one after
another) or **add**, set a **stacking cap** (the maximum combined discount) and derive the
**floor** from it: floor = list x (1 minus cap). The floor is the number no quote crosses without
an exception, and the policy names who may approve one (typically one person, the CEO or
commercial lead) and where exceptions are recorded. If the floor sits below the cost to serve,
the cap is wrong (see the margin floor in `finance-based-pricing-advisor`).

### Penetration pricing, done on purpose

A low early price can be a sound bet: Simon and Nagle both describe penetration pricing as a
deliberate strategy to win share or a reference customer. It becomes *accidental* under-pricing
when three things are missing:

1. **A written give** (the case study, the reference call, the data access).
2. **A written step-up**: the date and the price it moves to, in the contract, not in an email.
3. **An expiry**: penetration terms never stack with other discounts and never renew silently.

In practice the first price becomes the reference point for every renewal conversation, so a
penetration deal without a step-up clause becomes the customer's permanent reference price.

### The ROI gate

In value-based selling the customer must be able to justify the fee internally. Set a minimum
**value multiple**: annual value the product promises divided by annual subscription. Two rules
keep it honest:

- Measure it on what the contract commits you to deliver, not on the best-case outcome. If the
  contract promises recommendations, do not compute ROI on savings the customer must implement to
  realise.
- Exclude one-off fees from the multiple; they belong in payback, not in the recurring value case.

A quote that fails the gate is a qualification signal (wrong customer, wrong scope or too few
units), not a prompt to discount below the floor.

### Bundling rules

Decide which modules are always sold together and say so in the policy. If two capabilities only
deliver the promised value together, selling them separately invites a customer to buy the half
that cannot work and churn (Ramanujam & Tacke). Allow unbundling only where a module has
stand-alone value and a named customer asking for it.

## Application

Work through the steps in order, one at a time, asking the user for the inputs each needs. Use
real signed numbers wherever they exist; mark any illustrative number as such.

### Step 1: Build the precedent register

Ask for every signed or verbally agreed deal. For each, capture: customer (or anonymised label),
unit and count, recurring fee, one-off fees, minimum term, notice period, step-ups, outcome tiers,
special clauses that affect price (most-favoured-customer clauses, price locks). Normalise the
recurring fee to one value unit. Flag any deal whose unit is unclear and stop until it is confirmed.

### Step 2: Name the goal of this pricing period

Ask the user to pick one primary goal for the next two to four quarters: penetration (logos and
references), revenue per customer, or margin. The goal decides how generous the give-get ladder
is. Record it; it is the test for every later rule.

### Step 3: Set list price

Anchor list on the value case of the median target customer, cross-checked against the
precedents from Step 1. State whether list is one price for everyone or banded, and why. Prefer
one price unless the value metric is genuinely unknowable before purchase (bands built on data
the customer cannot supply before signing will not work).

### Step 4: Write the give-get ladder

For each discount, write one row: give, discount, stacks with, evidence required. State whether
discounts compound or add, set the stacking cap, compute the floor, check it against cost to
serve, and name the exception approver.

### Step 5: Write the penetration rule

Who qualifies, the size of the discount, the give, the step-up date and price, the expiry, and
"never combined with other discounts".

### Step 6: Set the ROI gate and bundling rules

Minimum value multiple, measured on the contractual promise. List what is always bundled and the
only permitted unbundled items.

### Step 7: Run the deal test

Re-price every precedent and the next two pipeline deals through the policy. For each, report:
policy price, actual price, variance, and whether the variance is explained by a written rule.
Unexplained variance is the to-do list. For each off-policy precedent choose one: grandfather
until renewal, migrate at renewal with written notice, or log as a permanent exception. Finish by
setting a review date (six to twelve months
out) and the trigger that would bring it forward, such as most deals closing at the cap or the
ROI gate rejecting most qualified prospects.

### Output

```
Price book (one page)
  Goal for the period: ...
  Value unit: ...
  List: ...
  Annual uplift: fixed % or index
  Earned discounts: give | discount | stacks with | evidence
  Stacking: compound or add | cap ... | floor ... | cost to serve ... | exception approver ...
  Penetration: who | discount | give | step-up date and price | expiry
  ROI gate: minimum multiple, measured on ...
  Bundling: always together ... ; separable only ...
Deal test: precedent / pipeline deal | policy price | actual | variance | explained by
Trade-off named: what this policy gives up
Review: date, and the trigger that brings it forward
Next actions: owner, step, date
```

## Examples

### Worked example: a fleet software product with five inconsistent contracts

All figures are illustrative.

**Context.** A twelve-person company sells route and maintenance analytics to logistics
operators, priced per vehicle. Five contracts are signed. The founder asks the commercial lead
for "a pricing model sales can use".

**Step 1.** Five contracts are signed. Customer A pays a flat monthly fee per depot, covering 40
vehicles; B and C pay per vehicle at different rates; D pays per vehicle with a
most-favoured-customer clause; E, a national carrier, pays half of list for its first year in
exchange for two reference calls a quarter. Normalising A to per vehicle shows it is the cheapest
customer, which the raw fees hid.

**Step 2.** Goal: penetration. The company needs references in a conservative industry.

**Step 3.** List is one price per vehicle. Banding by fuel spend was rejected because operators
cannot supply it at quote time.

**Step 4.** Ladder: a committed rollout schedule earns 10%; annual prepayment earns 5%; vehicles
beyond the 500th earn 20%. Discounts add, and the stacking cap is 30%, so the floor is list x
0.70, which sits comfortably above the cost to serve per vehicle. Exceptions below the floor need
the CEO's sign-off and are logged in the precedent register.

**Step 5.** E's deal is confirmed as deliberate penetration. The gap found is that the step-up
date and price live in an email thread. Action: move both into the contract's commercial
schedule before the first anniversary.

**Step 6.** The contract commits to a quarterly list of costed savings recommendations, not to
realised savings. ROI is computed on the costed value of those recommendations, discounted by the
share customers typically implement (assumed 50% here), with a minimum multiple of 4x. At list
price this qualifies fleets above a known size; smaller fleets are a qualification conversation
rather than a discount.

**Step 7.** Four of five precedents fit the policy. D's most-favoured-customer clause would be
triggered by E's price unless the penetration rule excludes time-limited reference deals; that
exclusion is added to the policy and raised with D at renewal. Review set for six months out, or
sooner if most new deals close at the cap.

**Trade-off named.** A firm list with earned discounts makes small first deals harder to close
than a low list would. The company accepts that in exchange for having something to trade.

### Counter-example: "just give them a number"

A founder prices each deal on the call. After a year, nine customers sit on nine structures. A new
enterprise buyer hears from a peer what an early customer pays and asks for the same price across
300 seats. There is no floor, no written give behind the low price, and no step-up clause. The
company either accepts a price it never meant to offer at scale or refuses and starts the
relationship badly.

What was missing: a precedent register would have shown the exposure, a floor would have given
the founder a number to hold, and a penetration rule with a written give and expiry would have
kept the low price from becoming the reference.

## Common Pitfalls

### Pitfall 1: Comparing prices in different units

**Symptom.** A per-site contract is compared directly with per-seat or per-device contracts.

**Consequence.** The review concludes the wrong customer is expensive or cheap and sets list from
a distorted precedent.

**Fix.** Normalise every precedent to one value unit in Step 1 and refuse to proceed while any
unit is uncertain.

### Pitfall 2: Discounts with no give

**Symptom.** "We can do 20% off" appears in the first call, unrequested and untraded.

**Consequence.** Realised price drifts down, and the customer learns that list is a fiction.

**Fix.** Every discount in the ladder names its give. Sales may offer a discount only by naming
what the customer does in return.

### Pitfall 3: Penetration without a step-up clause

**Symptom.** The low launch price is agreed "for now" with the increase described verbally.

**Consequence.** The low price becomes the renewal anchor and, through most-favoured-customer
clauses, a reference for other customers.

**Fix.** Step-up date and price written in the commercial schedule; penetration never stacks and
never renews silently.

### Pitfall 4: ROI computed on a promise you did not make

**Symptom.** The value case uses outcomes the customer must realise, while the contract only
commits to outputs you deliver (such as a list of recommendations), or the case counts one-off
fees as recurring value.

**Consequence.** The customer's finance team rebuilds the case, gets a lower multiple and stalls
the renewal.

**Fix.** Compute the multiple on what the contract commits you to deliver and keep one-off fees
in payback only.

### Pitfall 5: Banding on data nobody has at quote time

**Symptom.** List price depends on a metric (usage volume, spend under
management, transactions) the buyer cannot
measure until after onboarding.

**Consequence.** Sales guesses the band, or the band is renegotiated after go-live.

**Fix.** Use a single list price, or band only on a metric known before signing.

## References

- **Thomas Nagle, John Hogan & Joseph Zale**: *The Strategy and Tactics of Pricing* (5th ed.,
  Pearson, 2011). Price policy as its own discipline, discount rules, price fences and
  segmentation.
- **Madhavan Ramanujam & Georg Tacke**: *Monetizing Innovation* (Wiley,
  2016). Designing the offer around willingness to pay; bundling only what belongs together.
- **Michael Marn & Robert Rosiello**: "Managing Price, Gaining Profit" (*Harvard Business Review*,
  1992). The pocket-price waterfall: how list price leaks through discounts and concessions.
- **Hermann Simon**: *Confessions of the Pricing Man* (Springer, 2015). Price as the strongest
  profit lever; penetration versus skimming as deliberate strategies.
- **Related Hornero skills:**
  - [`finance-based-pricing-advisor`](../finance-based-pricing-advisor/SKILL.md): choose the
    pricing method, value metric and margin floor before writing the price book.
  - [`contract-negotiation`](../contract-negotiation/SKILL.md): takes this skill's floor and
    give-get ladder into a specific negotiation.
  - [`revenue-architecture`](../revenue-architecture/SKILL.md): where pricing sits in the wider
    revenue system.
  - [`chronicle-record`](../chronicle-record/SKILL.md): record the price book as a decision so
    the next review starts from it.
