# Business-Type And Industry KPI Library

This document is a reference library of commonly used KPIs and management metrics.

It should be used after the business has been classified by type, stage, and industry constraints. It is not a command to track everything at once.

## How To Use This Library

1. Start with the base business type.
2. Filter the metric set by the current venture stage.
3. Add the relevant industry overlay if the business operates in a regulated or structurally unusual sector.
4. Define the formula, owner, review cadence, and action threshold for each selected metric.
5. Keep gate metrics, optimization metrics, and scale metrics separate.

Hybrid businesses should keep separate sub-scorecards for each economic layer before rolling them up into a blended executive view.

## Abbreviation Convention

Where a metric has a widely used abbreviation, this library uses the format Full Name (ABBR) on first mention.

## Common KPI Abbreviation Index

This section exists so widely known metrics are easy to spot without scanning every business-type table.

| Abbreviation | Full name | Typical use |
| --- | --- | --- |
| CAC | Customer acquisition cost | acquisition efficiency |
| CPA | Cost per acquisition | paid-channel efficiency |
| ROAS | Return on ad spend | paid-marketing efficiency |
| MER | Marketing efficiency ratio | blended marketing efficiency |
| LTV | Lifetime value | long-run customer value |
| MRR | Monthly recurring revenue | recurring revenue run rate |
| ARR | Annual recurring revenue | annualized recurring revenue base |
| ARPA | Average revenue per account | monetization per account |
| ARPU | Average revenue per user | monetization per user |
| AOV | Average order value | order monetization |
| GRR | Gross revenue retention | recurring revenue durability |
| NRR | Net revenue retention | recurring revenue expansion quality |
| GMV | Gross merchandise value | marketplace scale |
| NPS | Net promoter score | customer advocacy and satisfaction |
| SLA | Service-level agreement | contractual service reliability |
| DSO | Days sales outstanding | receivables collection speed |
| CCC | Cash conversion cycle | working-capital pressure |
| OEE | Overall equipment effectiveness | production efficiency |
| OTIF | On-time in-full delivery | delivery reliability |
| RevPAR | Revenue per available room | hospitality yield |
| EBITDA | Earnings before interest, taxes, depreciation, and amortization | operating-profit proxy |
| FCF | Free cash flow | cash generation after operating and capital needs |
| NOI | Net operating income | property operating profitability |

## Universal Metric Families

| Metric family | Common examples | Why it matters |
| --- | --- | --- |
| Demand and acquisition | lead volume, conversion rate, customer acquisition cost (CAC), pipeline coverage | shows whether demand is reachable and acquisition is efficient |
| Activation and onboarding | activation rate, onboarding completion, time to first value | shows whether new customers actually reach first success |
| Retention and repeat behavior | renewal, repeat purchase, logo churn, gross revenue retention (GRR), net revenue retention (NRR) | shows whether value persists after the first sale |
| Monetization and revenue quality | average revenue per account (ARPA), take rate, average order value (AOV), upsell rate, realization rate | shows how well value is being captured |
| Margin and unit economics | gross margin, contribution margin, customer lifetime value (LTV), CAC payback, project margin | shows whether growth creates or destroys economic value |
| Operations and delivery | cycle time, fill rate, first-pass yield, utilization, service-level agreement (SLA) attainment | shows whether the business can deliver consistently |
| Capital and cash | burn, runway, days sales outstanding (DSO), inventory days, cash conversion cycle (CCC) | shows how quickly growth creates financing pressure |
| Quality, trust, and risk | defect rate, dispute rate, chargeback rate, safety incidents, compliance exceptions | shows whether the business is building fragile growth |

## Investor-Facing Pitch Metrics

Investors do not use one universal scorecard for every business. The right investor-facing metric set depends on business type, stage, and the maturity of the evidence base.

That said, a strong pitch usually makes the main proof metrics easy to find.

### Cross-Business Investor Metrics

| Metric | What investors use it for | Notes |
| --- | --- | --- |
| Revenue and revenue growth rate | shows scale and growth trajectory | usually shown monthly, quarterly, and year over year where relevant |
| Gross margin | shows basic economic quality | one of the first filters for business quality |
| Contribution margin | shows whether incremental growth is actually healthy | often more decision-useful than gross margin alone |
| Net burn | shows monthly cash loss after inflows | stronger than gross burn for fundraising planning |
| Gross burn | shows total cash spent before inflows | useful for cost discipline |
| Runway | shows how long the business can operate before needing more capital | should be tied to downside assumptions |
| Cash balance | shows immediate financing position | usually shown with runway |
| Payback period | shows how fast invested growth spend is recovered | common in both sales-led and operational scale stories |
| EBITDA or EBIT margin | shows operating profitability or path to profitability | more relevant in later-stage and non-startup businesses |
| Free cash flow (FCF) or FCF margin | shows actual cash generation after operating and capital needs | especially relevant in mature or capital-intensive models |
| Working capital intensity | shows how much cash growth consumes | important in commerce, manufacturing, and logistics |
| Revenue concentration | shows customer or channel dependency risk | investors often ask about top-customer exposure |
| TAM, SAM, and SOM | shows market context and reachable ambition | should support the story, not replace execution proof |

### Recurring-Revenue And SaaS Investor Metrics

| Metric | What investors use it for | Notes |
| --- | --- | --- |
| Annual recurring revenue (ARR) | core recurring scale metric | usually the headline number in SaaS fundraising |
| Monthly recurring revenue (MRR) | short-cycle recurring scale metric | useful for early-stage momentum |
| ARR or MRR growth rate | shows pace of recurring expansion | often shown month over month and year over year |
| Net revenue retention (NRR) | shows expansion quality of the installed base | very important in B2B SaaS |
| Gross revenue retention (GRR) | shows durability before upsell effects | helps separate product value from expansion motion |
| Logo churn | shows customer loss rate | investors often want both logo and revenue churn |
| Customer lifetime value to customer acquisition cost ratio (LTV:CAC) | shows acquisition efficiency relative to value captured | weak when retention data is immature |
| Customer acquisition cost (CAC) payback period | shows speed of CAC recovery | usually gross-margin adjusted |
| Magic Number | shows sales-efficiency leverage from sales and marketing spend | more useful once revenue motion is somewhat stable |
| Rule of 40 | balances growth and profitability in one lens | more relevant in later-stage software businesses |
| Net dollar retention or net revenue retention | shows expansion and contraction combined | use one consistent term in the pitch |
| Sales pipeline coverage | shows whether bookings targets are supported by pipeline | useful in sales-led SaaS |

### Marketplace, Commerce, And Transaction Investor Metrics

| Metric | What investors use it for | Notes |
| --- | --- | --- |
| Gross merchandise value (GMV) | shows transaction scale | should not be confused with platform revenue |
| Take rate | shows monetization of GMV | major value-capture metric |
| Orders or transactions growth | shows marketplace or commerce momentum | useful with active buyer and seller growth |
| Active buyers and active sellers | shows network breadth | both sides matter in marketplaces |
| Liquidity rate | shows whether the market actually clears | key marketplace health indicator |
| Repeat purchase or repeat transaction rate | shows post-first-order durability | helps separate paid growth from real pull |
| Contribution margin after fulfillment and returns | shows whether scaled volume creates value | important in commerce |
| Customer acquisition cost (CAC) and return on ad spend (ROAS) | shows acquisition efficiency | investors often ask for blended and paid-only views |
| Inventory turns and stock-out rate | shows inventory discipline | important for commerce and retail |

### Services, Manufacturing, And Asset-Heavy Investor Metrics

| Metric | What investors use it for | Notes |
| --- | --- | --- |
| Backlog | shows contracted future work | important in services, construction, and industrial work |
| Billable utilization | shows labor-capacity use | common in services businesses |
| Revenue per full-time equivalent (FTE) | shows productivity per employee base | useful in labor-led models |
| Project or unit gross margin | shows delivery economics | investors often want visibility by offer or SKU |
| Capacity utilization | shows how much installed capacity is used | important in manufacturing and infrastructure |
| Overall equipment effectiveness (OEE) | shows production efficiency and reliability | stronger than output volume alone |
| On-time in-full delivery (OTIF) | shows operational execution quality | important for customer retention and trust |
| Yield, defect rate, or scrap rate | shows process quality and waste | useful in physical production businesses |
| Cash conversion cycle (CCC) | shows how much cash gets trapped in growth | important in inventory-heavy businesses |
| Capital expenditure (CapEx) intensity | shows how much fixed investment growth requires | major investor concern in asset-heavy models |

### Investor-Pitch Packaging Rules

- Put the few headline metrics on one page before the full operating scorecard.
- Show trend, not just the latest point.
- Separate validated metrics from directional estimates.
- Use business-type-specific metrics instead of forcing every pitch into SaaS terminology.
- Be ready to reconcile pitch metrics back to the financial model and cash plan.

## 1. Software And SaaS

| Metric | What it tracks | Notes |
| --- | --- | --- |
| Website visitor-to-signup conversion | top-of-funnel efficiency into accounts | useful in product-led motions |
| Lead-to-demo conversion | demand quality in sales-led motions | pair with ideal customer profile (ICP) fit |
| Demo-to-close rate | sales effectiveness | segment by channel and segment |
| Trial-to-paid conversion | monetization of activated users | especially useful in self-serve SaaS |
| Activation rate | share of new accounts reaching first meaningful outcome | define activation explicitly |
| Time to first value | speed of first realized benefit | strong leading retention indicator |
| Weekly active users (WAU), monthly active users (MAU), or daily active users (DAU) to MAU | repeat usage and stickiness | choose the cadence that matches product frequency |
| Feature adoption depth | usage of core workflows or premium capabilities | good for expansion readiness |
| Gross revenue retention (GRR) | recurring revenue kept before expansion | GRR = retained starting recurring revenue / starting recurring revenue |
| Net revenue retention (NRR) | recurring revenue kept after expansion and contraction | NRR above 100 percent often signals strong expansion |
| Logo churn | customer count lost | separate voluntary and involuntary churn where possible |
| Annual recurring revenue (ARR) | annualized recurring revenue base | useful for annual planning and investor communication |
| Expansion monthly recurring revenue (MRR) | upsell, seat growth, usage expansion | shows whether value deepens over time |
| Average revenue per account (ARPA) or user (ARPU) | revenue per account or user | segment by plan, cohort, and channel |
| Customer acquisition cost (CAC) payback period | time to recover acquisition cost from gross profit | use gross-margin-adjusted acquisition payback |
| Customer lifetime value (LTV) | expected gross-profit contribution over the customer lifetime | use cautiously when retention evidence is still weak |
| Gross margin | revenue left after direct delivery cost | watch hosting and support cost creep |
| Support tickets per account | product friction and support burden | useful by cohort or plan |
| Uptime or service-level agreement (SLA) attainment | service reliability | critical in enterprise and infrastructure products |

## 2. Services And Professional Services

| Metric | What it tracks | Notes |
| --- | --- | --- |
| Lead-to-proposal conversion | quality of sales qualification | useful for agency and consulting models |
| Proposal win rate | commercial competitiveness and scoping quality | analyze by offer and segment |
| Average sales cycle length | time from lead to signed work | important for cash planning |
| Backlog coverage | booked work relative to delivery capacity | often measured in weeks or months |
| Billable utilization | share of available time billed to clients | core capacity metric |
| Realization rate | share of billable value actually captured | reveals discounting and scope leakage |
| Project gross margin | margin after direct delivery labor and direct costs | core project economics metric |
| Project overrun rate | budget or schedule slippage | useful by project type |
| On-time delivery rate | delivery reliability | important for client trust |
| Rework rate | avoidable repeat work | good quality metric |
| Client retention rate | ongoing client continuity | especially relevant for retainers and repeat business |
| Net revenue retention (NRR) by client | growth or shrinkage within existing accounts | useful for managed-service models |
| Upsell or cross-sell rate | expansion within client base | good indicator of account depth |
| Revenue concentration | dependency on top clients | track revenue share of top 5 or top 10 accounts |
| Days sales outstanding (DSO) | speed of cash collection | critical in service businesses |
| Revenue per full-time equivalent (FTE) | productivity relative to headcount | best compared by delivery model |

## 3. Manufacturing

| Metric | What it tracks | Notes |
| --- | --- | --- |
| Demand forecast accuracy | quality of demand planning | affects inventory and production schedules |
| Capacity utilization | share of installed production capacity used | low or high extremes can both be risky |
| Overall equipment effectiveness (OEE) | availability x performance x quality | common factory control metric |
| Throughput | units produced per period | track by line or plant |
| First-pass yield | share of units produced correctly the first time | strong process quality metric |
| Scrap rate | material lost during production | direct margin leakage |
| Defect rate or parts per million (PPM) | quality failure frequency | useful in regulated and precision industries |
| On-time in-full delivery (OTIF) | delivery reliability to customers | useful for customer service and supply-chain control |
| Inventory turns | speed of inventory movement | working-capital and forecasting signal |
| Days inventory outstanding (DIO) | number of days inventory sits before sale | complements inventory turns |
| Supplier defect rate | upstream quality reliability | good procurement control metric |
| Supplier on-time delivery | inbound supply reliability | useful for production continuity |
| Cash conversion cycle (CCC) | cash tied up in inventory and receivables minus payables | especially important in physical goods models |
| Unit gross margin | profit per unit after direct production cost | should be watched by stock keeping unit (SKU) family |
| Safety incident rate | operating safety and control discipline | essential for plant environments |

## 4. Commerce And Retail

| Metric | What it tracks | Notes |
| --- | --- | --- |
| Traffic or sessions | top-of-funnel demand volume | segment by channel |
| Conversion rate | share of visitors who purchase | core storefront efficiency metric |
| Average order value (AOV) | revenue per order | useful with units per transaction |
| Cart abandonment rate | leakage between intent and purchase | useful for checkout optimization |
| Gross margin percent | merchandise profitability before fulfillment and returns | do not confuse with contribution margin |
| Contribution margin after shipping and returns | true economics after variable costs | better scale metric than revenue alone |
| Repeat purchase rate | frequency of second and later orders | strong signal of product-market pull |
| Purchase frequency | average order cadence by customer | useful in replenishment businesses |
| Return rate | post-purchase quality or expectation mismatch | high-impact margin destroyer |
| Inventory turnover | speed of inventory movement | working-capital control metric |
| Sell-through rate | share of inventory sold in a period | useful for assortment performance |
| Stock-out rate | lost sales due to unavailable inventory | important for demand planning |
| Fulfillment time | speed from order to delivery | customer experience metric |
| Cost per acquisition (CPA) | acquisition cost at the campaign or channel level | useful when comparing paid channels |
| Customer acquisition cost (CAC) | acquisition efficiency | separate blended CAC from paid CAC |
| Return on ad spend (ROAS) or marketing efficiency ratio (MER) | marketing efficiency | MER = total revenue / total marketing spend |

## 5. Marketplaces And Platforms

| Metric | What it tracks | Notes |
| --- | --- | --- |
| Active supply | participating sellers, providers, or listings | should be quality-adjusted where possible |
| Active demand | active buyers, customers, or requesters | pair with demand frequency |
| Supply activation rate | share of newly acquired supply that becomes transactable | useful early marketplace metric |
| Demand activation rate | share of new users who create real demand | helps separate browsing from intent |
| Liquidity rate | share of demand or supply that successfully matches | definitions vary by marketplace |
| Match rate | percent of requests matched to viable supply | close cousin of liquidity |
| Fill rate | percent of demand fulfilled | important in service and staffing marketplaces |
| Time to match | speed of connecting both sides | major user-experience metric |
| Gross merchandise value (GMV) | gross merchandise value flowing through the platform | scale measure, not margin measure |
| Take rate | platform revenue as a share of GMV | core monetization metric |
| Repeat transaction rate | frequency of return use | strong network health signal |
| Cohort retention by side | supply and demand retention separately | both sides need their own cohorts |
| Cancellation or dispute rate | trust and execution quality | often sensitive to growth quality |
| Off-platform leakage | transactions moving outside the platform | shows moat and trust weakness |
| Contribution margin per transaction | net economic value after transaction-level costs | needed before aggressive scaling |

## 6. Subscription And Membership Businesses

| Metric | What it tracks | Notes |
| --- | --- | --- |
| Subscriber acquisition cost | cost to add a paying subscriber | useful across media, product, and service memberships |
| Trial start rate | top-of-funnel conversion into trial | where trials exist |
| Trial-to-subscriber conversion | monetization of interested users | pair with activation quality |
| Subscription revenue | recurring revenue base | track monthly and annual separately |
| Average revenue per subscriber | monetization depth | segment by plan and tenure |
| Renewal rate | share of subscribers renewing | main retention metric in term-based models |
| Gross churn | subscribers or revenue lost in a period | separate customer and revenue views |
| Pause rate | temporary suspensions | common in physical-subscription models |
| Reactivation rate | return of paused or churned subscribers | useful recovery metric |
| Engagement frequency | how often members consume value | reading, attendance, use, or order cadence |
| Failed payment rate | billing reliability | important source of involuntary churn |
| Contribution margin per subscriber | margin after direct service, shipping, and support cost | better than revenue-only tracking |
| Lifetime months | average duration of subscription | practical lifetime value (LTV) input |
| On-time fulfillment | delivery reliability for physical memberships | key trust metric |

## 7. Media, Content, And Ad-Supported Businesses

| Metric | What it tracks | Notes |
| --- | --- | --- |
| Monthly active users (MAU) | active audience scale | useful top-line engagement metric |
| Daily active users (DAU) to monthly active users (MAU) ratio | habit strength | useful for high-frequency products |
| Sessions per user | repeat visitation | pair with channel mix |
| Time spent per user | depth of engagement | do not optimize blindly if quality drops |
| Content completion rate | content relevance and consumption quality | useful in video, audio, and courses |
| Subscriber conversion rate | audience to paid subscriber conversion | important in freemium media models |
| Ad impressions per user | monetizable inventory volume | balance against user experience |
| Ad fill rate | percent of ad inventory sold | core monetization control |
| Effective cost per mille (eCPM) or cost per mille (CPM) | yield per thousand impressions | compare by geography and audience quality |
| Revenue per mille (RPM) | revenue per thousand sessions or page views | integrated yield metric |
| Subscriber churn | paid-audience retention | important in premium media |
| Open rate or click-through rate | response to newsletters and notifications | good distribution metric |
| Revenue per active user | monetization efficiency of audience base | good blended benchmark |
| Content production cycle time | speed of content creation | operational efficiency metric |

## 8. Education And Training

| Metric | What it tracks | Notes |
| --- | --- | --- |
| Lead-to-enrollment conversion | effectiveness of admissions or sales | segment by program |
| Cost per enrollment | acquisition efficiency | important in bootcamps and training providers |
| Start rate | share of enrolled learners who actually begin | reveals onboarding friction |
| Time to first lesson | speed to first value | useful in online learning |
| Attendance rate | engagement in live delivery models | relevant for cohorts and classrooms |
| Course completion rate | completion of enrolled program | core learner success metric |
| Assessment pass rate | mastery and instruction quality | common in certifications |
| Certification or credential attainment | formal outcome rate | useful in career-oriented programs |
| Learner satisfaction or net promoter score (NPS) | perceived learner value | pair with objective outcomes |
| Placement or outcome rate | real-world result after training | critical in career-linked education |
| Renewal or upsell rate | progression into advanced programs | monetization depth |
| Instructor utilization | teaching capacity usage | operational control metric |
| Gross margin per cohort | economics of each learning group | useful in cohort-based delivery |
| Bad debt or financing default rate | payment collection quality | relevant when tuition financing exists |

## 9. Logistics, Mobility, And Field Services

| Metric | What it tracks | Notes |
| --- | --- | --- |
| On-time pickup or delivery rate | service reliability | core customer promise metric |
| First-time fix rate | percentage of jobs solved in one visit | essential in maintenance and repair |
| Route density | jobs or stops per route area | major efficiency driver |
| Vehicle or technician utilization | productive use of fleet or labor capacity | main capacity metric |
| Stops or jobs per route | throughput per route or technician | good productivity measure |
| Cost per stop, mile, or job | unit delivery cost | choose the unit that matches the model |
| Empty miles or deadhead rate | non-productive travel | major leakage metric |
| Average response time | speed from request to service start | important in urgent service models |
| Service-level agreement (SLA) attainment | reliability against contractual standards | especially important in business-to-business (B2B) service |
| Damage or loss rate | quality and liability exposure | relevant in freight and delivery |
| Claims rate | customer issue frequency | good quality signal |
| Fuel or energy cost per mile | variable cost efficiency | critical when energy costs swing |
| Revenue per route, day, or technician | monetization of deployed capacity | useful for staffing and routing decisions |
| Safety incident rate | operating and insurance risk | essential in fleet operations |

## 10. Hybrid Businesses

Hybrid businesses should not force all performance into one blended dashboard too early. The scorecard should first preserve the economics of each layer, then add a small executive roll-up.

| Metric | What it tracks | Notes |
| --- | --- | --- |
| Revenue by layer | recurring, one-time, transactional, and service revenue separately | prevents mixed-model confusion |
| Gross margin by layer | margin profile of each revenue stream | shows which layer is actually scalable |
| Contribution margin by layer | economic quality after variable delivery cost | needed before allocation decisions |
| Retention or repeat by layer | persistence of each model component | do not combine unlike retention definitions |
| Cross-sell attach rate | movement from one layer to another | useful for product-plus-service models |
| Service-to-product conversion rate | share of service clients adopting product layer | common in agency-to-software hybrids |
| Blended contribution margin | aggregate economic quality across layers | useful only after layer scorecards are explicit |
| Cash conversion by layer | where cash is tied up or released | important when one layer funds another |
| Support burden per active customer | operational strain created by the total model | useful in hybrid recurring businesses |
| Capacity consumed by low-margin work | share of scarce capacity used on weak economics | good allocation metric |
| Working capital by layer | inventory, receivables, and prepayment dynamics | critical in physical-plus-service models |
| Payback by acquisition path | time to recover spend for each wedge or layer | compare direct and indirect motions |

## Industry Overlays

Industry overlays sit on top of the base business-type scorecard. They usually add risk, compliance, outcomes, capital, or workflow metrics that a generic dashboard would miss.

### Healthcare And Life Sciences

| Metric | What it tracks | Notes |
| --- | --- | --- |
| Patient acquisition cost | cost to acquire a new patient or account | distinguish provider and patient acquisition where relevant |
| Appointment utilization | share of available slots used | core capacity metric |
| No-show rate | lost utilization and care disruption | important in outpatient and therapy models |
| Time to treatment or time to diagnosis | operational speed to care | patient experience and outcome metric |
| Adherence rate | whether patients follow prescribed plan | strong outcome and retention indicator |
| Outcome improvement rate | clinical or wellness improvement | use model-specific outcome definitions |
| Readmission or adverse event rate | care quality and risk | especially relevant in higher-acuity models |
| Claims denial rate | reimbursement leakage | major finance and operations metric |
| Reimbursement cycle time | speed of cash collection from payers | working-capital signal |
| Provider utilization | productive use of clinician time | capacity planning metric |
| Compliance incident rate | regulatory and process control quality | must be tracked in regulated care environments |

### Financial Services, Fintech, And Insurance

| Metric | What it tracks | Notes |
| --- | --- | --- |
| Activated funded accounts | users who complete onboarding and become economically real | better than raw signups |
| Transactions per active account | depth of usage | strong retention proxy |
| Authorization approval rate | payment or transaction success | useful in payments businesses |
| Fraud loss rate | fraud cost as a share of volume or revenue | major trust and economics metric |
| Chargeback rate | dispute and loss exposure | especially important in payments |
| Know your customer (KYC) or know your business (KYB) pass rate | onboarding friction and compliance success | good funnel-control metric |
| Delinquency or default rate | credit risk quality | critical in lending |
| Loss ratio or combined ratio | claims economics | core insurance metric |
| Net interest margin or take rate | monetization quality | depends on the financial model |
| Reserve coverage | ability to absorb expected losses | important in credit and insurance contexts |
| Compliance exception rate | operational control quality | useful for audit readiness |

### Real Estate And Property

| Metric | What it tracks | Notes |
| --- | --- | --- |
| Occupancy rate | leased or booked capacity | primary utilization metric |
| Average lease term | durability of contracted revenue | useful in commercial property |
| Rent collection rate | actual cash realization | important for property operations |
| Days vacant | downtime between occupancies | revenue leakage metric |
| Tenant turnover rate | customer churn in physical occupancy models | pair with renewal rate |
| Leasing conversion rate | prospect-to-signed-lease efficiency | demand quality metric |
| Net operating income (NOI) margin | operating profitability of the asset | common property economics metric |
| Maintenance response time | operating service quality | relevant in managed property |
| Renewal rate | extension of current tenants or occupants | strong stability metric |
| Capital expenditure (CapEx) reserve coverage | readiness for major asset upkeep | important for long-term health |

### Construction And Industrial Projects

| Metric | What it tracks | Notes |
| --- | --- | --- |
| Backlog | signed but undelivered project value | demand visibility metric |
| Bid-hit ratio | wins relative to bids submitted | commercial efficiency |
| Schedule variance | deviation from planned timeline | important project-control metric |
| Cost variance | deviation from planned cost | crucial economics metric |
| Change-order rate | scope instability | useful for contract and execution discipline |
| Rework rate | avoidable repeat work | major quality and margin signal |
| Safety incident rate | operating risk and compliance | essential field metric |
| Equipment utilization | productive use of installed equipment | capacity control metric |
| Warranty claims rate | downstream quality failures | good long-tail quality signal |
| Cash conversion by project | working-capital behavior by job | important in milestone-billed work |

### Hospitality And Travel

| Metric | What it tracks | Notes |
| --- | --- | --- |
| Occupancy rate | sold room, seat, or capacity utilization | core utilization metric |
| Average daily rate (ADR) | average price per occupied unit | useful for yield and pricing control |
| Revenue per available room (RevPAR) or seat | monetization of available capacity | use the room or seat variant that matches the model |
| Booking conversion rate | demand capture efficiency | track by channel |
| Cancellation rate | volatility and demand quality | important in travel businesses |
| Repeat booking rate | loyalty and satisfaction | pair with acquisition mix |
| Guest satisfaction or net promoter score (NPS) | experience quality | useful leading retention metric |
| Ancillary revenue per guest | upsell beyond core booking | important monetization metric |
| Labor cost per occupied unit | variable labor efficiency | useful in hotels and managed travel |
| Service incident rate | operational failure frequency | strong trust and quality signal |

## Final Selection Rules

- Use a small proof spine in exploration and validation.
- Add operational and economic metrics only when the core demand and value hypotheses are credible.
- Segment metrics by wedge, channel, geography, product line, and customer type when those differences affect decisions.
- Keep definitions stable enough for comparison, but rewrite them when the business model changes.
- A metric is only a KPI if it has an owner, a review cadence, and a decision rule.

## Connection To The Rest Of The Wiki

- It extends [03-team-organization-and-kpis.md](./03-team-organization-and-kpis.md) with a fuller measurement reference.
- It should be selected in line with [02-business-types-and-value-creation-models.md](../00-foundations/02-business-types-and-value-creation-models.md).
- It should be mapped into [01-strategy-plan-and-execution-roadmap.md](../06-integrated-planning/01-strategy-plan-and-execution-roadmap.md).