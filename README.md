Hunter IM — From Digital Assets to Physical Inventory
Company-specific concept study: Couristan, Inc.

29 November 2026
Abstract
Hunter began as a study of funded inventory, replenishment, transaction verification and capital conservation. This paper investigates a simpler commercial application: adapting those principles to physical merchandise, where products have stock quantities, acquisition costs, sales prices, storage locations and supplier obligations. Couristan is the prospective case-study organization; no company records or internal systems have been inspected.

The proposed prototype operates beside existing warehouse and accounting software, using approved read-only records to explain stock discrepancies, estimate replenishment requirements and measure inventory economics. The study preserves original Hunter research results, separates historical observations from fictional examples, and defines a 25-question discovery process and a controlled development period.

SHFXPLL
Independent proposal • Not commissioned, endorsed or validated by Couristan. No production software or customer results are claimed.

1. The commercial research question
Can the same observation, inventory accounting and evidence-based control architecture developed for digital assets help a physical merchandise business understand what it owns, what it has sold, what is reserved and what it should replenish?
Why Couristan is a relevant case
Couristan’s public company profile describes a business established in 1926 with handmade and machine-made rugs, residential carpets and commercial/hospitality products. Its published locations include a High Point, NC showroom and a Dalton, GA distribution center. A 2021 company announcement describes modern material-handling systems at its Dalton warehouse. [3–5]

This is therefore not a proposal to replace paper records or assume an outdated warehouse. The opportunity is to identify any reporting, reconciliation, replenishment or cross-system exceptions that existing tools do not resolve efficiently. Their actual systems and needs are unknown until discovery.
What management might want to know
Operational question / Proposed Hunter IM output

What do we own and where is it?

SKU, location, condition, owned quantity and carrying value.

What can we promise to customers?

Available-to-promise quantity after holds and reservations.

What should we reorder?

Lead-time demand, safety stock and recommended order quantities.

Which stock is not selling?

Aging, turnover and slow-moving inventory exceptions.

Why do warehouse and accounting records differ?

Source-linked reconciliation and unresolved variance queue.

Which products contribute profit?

Sales, landed cost, returns and gross margin by SKU or collection.
Research position
Start with one collection and a historical period. Use anonymized exports, compare against approved company reports, and prove a measurable improvement before proposing larger deployment. No warehouse equipment, payment authority, autonomous purchasing or blockchain integration is required for the first pilot.
2. Preserved engineering evidence
The following values are transcribed from Research Paper I, the completed November 27 checkpoint. They establish prior research activity, not physical warehouse performance. [1]

Original study / Preserved result / interpretation

Oct. 20 inventory refill

1,132.165037 tokens required; 1,289.241911 restored; excess 157.076874; 0.0213612 SOL debit. Recorded confirmation, not independently reverified; excess tokens are not proof of profit.

Oct. 27 paper portfolios

15 assets; 73 observations; 7 budget levels; 210 paper positions; $3,930 virtual capital per strategy. Full exit +$27.1471; shave then exit +$34.2966; difference +$7.1495 (about 26.3%). Modeled, not realized.

Offline hybrid screens

30,660 mathematical screens; 444 conditional comparisons; 18 encounter signals. Oct. 29: 113 flagged scenarios, none verified as executable settlements.

Base controlled proof

100 USDC borrowed; 100.05 repaid; $1.209148 surplus; $1.292733 estimated fee; hypothetical net −$0.083585. Artificial local conditions.

Solana controlled proof

100 USDC; 902-byte transaction; 3.802194 USDC surplus and 0.006627113 WSOL residual; $0.000356 estimated base fee. Not verified net profit.

Extended Base / Solana studies

Base: 726 observations, 322 attempts, 184 local reversions. Solana: 1,076 jobs, 63 builds, 60 returned simulations. Zero market-derived settlements in either study.

Final checkpoint

3 worker interfaces; 4 final Base reversions; 2,769,914 gas units; $4.627416 estimated fee; $0 actual mainnet fees. 1,802 combined observation/job events; 248 receipts or simulations across stated studies; not successful trades.
Evidence boundaries: sequential dispatch and consolidated records verified; simultaneous execution and hybrid settlement unverified; combined profit null; decision DO_NOT_EXECUTE; broadcast false. No realized commercial profit is inferred.

3. Rearranging the existing skeleton
The central design choice is to preserve the original research directories and adapt a separate copy. Reuse must be verified by inspecting and testing the source; this paper is not a code audit.

Original component / Physical inventory equivalent / Action

Radar: market observation
- Physical inventory equivalent: Read inventory, orders, shipments and purchase records
- Action: Adapt input connectors
Exact asset addresses
- Physical inventory equivalent: SKU + variant + location + lot identifiers
- Action: Reuse identity pattern
Hunter 1: inventory restoration
- Physical inventory equivalent: Stock movement, replenishment and capital requirements
- Action: Adapt quantity and cost rules
Hunter 2: transaction worker
- Physical inventory equivalent: Purchase-order, receiving and sales-event validation
- Action: Replace chain execution with read-only record checks
Hunter 3: coordination
- Physical inventory equivalent: Collect results, reconcile and report exceptions
- Action: Adapt shared request/result protocol
Execution limits and recovery
- Physical inventory equivalent: Approval limits, missing data, bounded retries
- Action: Reuse control concepts
Raven Rug interaction
- Physical inventory equivalent: Employee dashboards and review decisions
- Action: Adapt selected interface patterns
Flash loans, DEXs, wallets
- Physical inventory equivalent: Not required for pilot
- Action: Disconnect entirely
Proposed data flow
Existing ERP / WMS / accounting exports → Radar import and validation → stock and cost workers → Hunter 3 reconciliation and exception review → warehouse and management dashboard.
New work, not merely renaming
Physical goods introduce units of measure, stock reservations, transit, damages, counting errors, returns, lead times and costing policies. Build adapters for these records, an event ledger with duplicate detection, role-based access and company-approved inventory valuation rules. Existing warehouse software remains the system of record. No write-back during initial testing.
4. Paper prototype: rug distribution
All values on this page and in the following examples are fictional. They are not Couristan inventory, prices, sales or margins.

Collection / Units / Acquisition value / Indicative sales value

Traditional
- Units: 800
- Acquisition value: $64,000
- Indicative sales value: $112,000
Contemporary
- Units: 1,200
- Acquisition value: $84,000
- Indicative sales value: $144,000
Outdoor
- Units: 400
- Acquisition value: $37,000
- Indicative sales value: $56,000
Total
- Units: 2,400
- Acquisition value: $185,000
- Indicative sales value: $312,000
Potential gross spread at the assumed selling prices: $127,000 before selling expenses, discounts, returns and any additional costs. This is neither realized revenue nor net profit. Illustrative slow-moving stock: $18,500 of acquisition value, included in the $185,000 total.
SKU-level reconciliation: TRAD-5X8-RED
Stock event / Units

Opening owned stock

100

Received and accepted

30

Shipped to customers

−40

Customer returns accepted

+5

Approved damaged-stock write-off

−2

Expected closing owned stock

93

Physical count

91

Unexplained variance

−2

At an assumed $80 carrying cost per unit, the unexplained shortage represents $160 of potential inventory adjustment. Hunter flags the variance rather than automatically recording a loss. A warehouse employee confirms counts, timing, shipment and adjustment records; accounting approves any correction.
Availability is different from ownership
Of the 93 expected units, suppose 12 are reserved and 3 are quarantined. Expected available stock = 78 units before the unresolved shortage. If both missing units were otherwise available, conservative availability becomes 76 pending review. Stock on order is not counted as on-hand.
5. Inventory economics and controls
Inventory restoration: the Hunter 1 analogy
Starting quantity Q₀ = 100 rugs; unit acquisition cost = $80. Sell 40 at $150 and replenish 40 at $80. Quantity conservation: Q₁ = Q₀ − Qsold + Qreceived = 100 after receipt.

Measure / Fictional amount

Opening inventory cost

$8,000

Sales proceeds (assume collected)

$6,000

Cost of goods sold (40 × $80)

$3,200

Gross profit before other expenses

$2,800

Replenishment cash outflow

$3,200

Cash retained after replenishment

$2,800

If replacement cost rises to $100, the replenishment outflow becomes $4,000 and retained cash falls to $2,000. Historical gross profit on the 40 sold units is still $2,800 at their assumed $80 carrying cost. The replacement cost changes future economics, not the historical cost of goods sold.
Reorder recommendation
Assume 5 units/day demand, 14 days supplier lead time and 20 units of safety stock. Reorder point = 5 × 14 + 20 = 90 units. With 78 available, 30 on order and no additional backorders, illustrative inventory position = 108. No reorder is triggered under this simple policy. If on-order supply is cancelled, position falls to 78 and a reorder review is triggered. Real rules must account for demand variability, minimum order quantities and reservations without double counting.
Control inherited from the original research
Hunter 1 reconciled a simulated 872,759-lamport debit: 1,000,000 exchange + 1,346,200 account funding + 14,999 estimated fee − 1,488,440 recovered reserves. Difference: zero. Gross spending still exceeded the 1,200,000-lamport limit. [1] In a warehouse, a $12,000 supplier order with an expected $4,000 credit is not an $8,000 upfront commitment. A $10,000 purchasing ceiling must still trigger review if gross payment is required first.
6. Proposed application and pilot tests
The employee-facing application
A web dashboard would show owned stock, committed stock, stock on order, aged inventory, inventory value and open exceptions. Selecting a SKU would expose its source records, calculation history and reconciliation status. Staff could acknowledge exceptions and request corrections; accounting and warehouse managers retain authority.

Acceptance test / Expected outcome

Import same receipt twice

Duplicate flagged; quantity not increased twice.

Same design, two sizes or colors

Separate product variants remain distinct.

Warehouse transfer

Location balances change; company total does not.

Customer reservation

Available quantity falls; owned quantity unchanged.

Damaged stock / return

Condition and approved accounting treatment preserved.

Missing or stale source file

Report identifies incomplete data; no false all-clear.

Physical count differs by two

Variance and value shown with source links.

Reorder exceeds spending ceiling

Recommendation flagged; no automatic order.

Historical gross margin

Matches approved records within agreed tolerance.
Illustrative development sequence
Phase 1: free discovery and paper prototype.

Phase 2: negotiate a paid development scope and secure sample exports.

Phase 3: implement read-only adapters and calculation rules.

Phase 4: validate against a historical period and staff-reviewed exceptions.

Phase 5: evaluate time saved, discrepancies found and recurring service value. A six-week pilot is an illustrative planning assumption, not a delivery commitment.

Potential introductory service: $200 per month for up to 40 agreed automated monitoring hours at $5/hour, only after validation and subject to actual requirements. Custom development is separate. Couristan may require a different service scope and price. Customer data and funds must remain isolated from Hunter trading research.
7. Employer discovery questionnaire
Questions 1–13 • Designed for inventory, warehouse, purchasing, IT and accounting personnel.

1. Which ERP, warehouse management and accounting applications are currently in use?

2. Which inventory tasks still require manual spreadsheets, reconciliation or repeated data entry?

3. How are SKUs, collections, styles, sizes, colors, lots and discontinued products identified?

4. Which products are counted by piece, roll, length, area or another unit of measure?

5. Which warehouses, showrooms, third-party locations and transit locations should be included?

6. How do purchase orders, supplier acknowledgments, receipts and landed costs enter the system?

7. How are sales orders, reservations, backorders, shipments and cancellations recorded?

8. How do warehouse transfers and inventory in transit affect availability and ownership?

9. How are damaged, quarantined, returned, sampled or discontinued goods classified?

10. What inventory costing method and landed-cost allocations does accounting use?

11. How often are cycle counts and full counts performed, and who approves adjustments?

12. What are the most common inventory discrepancies, and how long do they take to resolve?

13. Which source reports are trusted as the authoritative inventory and financial records?
8. Discovery questionnaire (continued)
Questions 14–25 • Purchasing, financial controls, security and commercial acceptance.

14. What supplier lead times, minimum order quantities and purchasing constraints apply?

15. How do you determine safety stock, reorder points and seasonal demand?

16. How do you identify slow-moving, aged or obsolete merchandise and decide markdowns?

17. Which margin, turnover, stockout and fulfillment metrics matter to management?

18. How do freight, duties, storage, discounts and returns affect product-level profitability?

19. What spending, adjustment and purchase-order approvals must the software respect?

20. Can approved read-only exports or APIs be provided, and how frequently are they refreshed?

21. Which roles may view costs, sales, customer details and warehouse records?

22. What security, retention, hosting and vendor-access requirements must be satisfied?

23. Which historical sample period or collection would make a useful controlled pilot?

24. What numerical accuracy, time savings or exception-resolution targets would justify adoption?

25. Who owns the pilot decision, and what development arrangement, support and budget would management consider?
Discovery deliverable
Convert answers into an agreed data dictionary, source mapping, calculation rules, access matrix, exception policy and acceptance criteria. Do not request live credentials or sensitive records during the initial consultation. If the employer identifies no unmet need, stop rather than duplicate an existing capability.
9. Conclusion and references
Hunter IM is the proposed third application of the same coordinated research architecture. Where Hunter III examined digital assets and Hunter AC proposed financial operations support, Hunter IM focuses on the physical inventory that generates revenue for a merchandise business.

The original research established that financial results must account for quantities, costs, obligations, recovered capital and restrictions, and that a worker must distinguish verified results from rejected or uncertain outcomes. Physical inventory presents the same need for disciplined accounting, but its operational rules and integrations must be developed and tested independently.

The research question is not whether a rug distributor needs another calculator. It is whether Hunter can identify a specific gap in existing processes and make inventory information easier to reconcile, explain and use. The proposed consultation and paper prototype provide a low-risk way to investigate that question.
References and provenance
[1] Hairston, K. L. K. (2026, November 27). Hunter III: The Birth of a Coordinated Intelligence. Internal research paper; sections 3–14, 17–20. User-supplied checkpoint record, including historical and simulated experiments.

[2] Hairston, K. L. K. (2026). Hunter AC: From Coordinated Intelligence to Financial Control. Research Paper II. Prior proposed trucking case study; no production accounting validation.

[3] Couristan. Company Profile. https://www.couristan.com/company/ (accessed November 29, 2026).

[4] Couristan Contract & Hospitality. Locations. https://hospitality.couristan.com/contact/locations/ (accessed November 29, 2026).

[5] Couristan. Couristan Honors 95 Years in Business as Family Ownership (February 16, 2021). https://www.couristan.com/couristan-honors-95-years-in-business-as-family-ownership/ (accessed November 29, 2026).
Research integrity declaration
No new live transactions, code changes, warehouse testing or customer commitments are claimed. The original source archives were not opened or rerun for this paper. All physical inventory examples and commercial terms are hypothetical. Existing company software and actual internal requirements remain unverified. This independent proposal is not an audited or peer-reviewed study.
