# Financial Modeling

Financial modeling is the process of turning business assumptions into a structured numerical system. A financial model should explain how the business works, not just what the spreadsheet outputs.

The model should connect:

- pricing
- volume assumptions
- channel assumptions
- headcount
- operating costs
- capital needs
- revenue growth
- cash flow

## Why It Matters

A good model is a decision tool. It helps the team understand:

- what drives revenue
- what drives cost
- how sensitive the business is to changes in assumptions
- when cash stress appears
- what growth pace is realistic

The right model depth depends on the stage of the business. Early models should be simpler but brutally honest. Later models can become more detailed once key assumptions have earned that precision.

## The Main Building Blocks

### Revenue Drivers

Examples:

- price
- number of customers
- number of units
- conversion rate
- repeat purchase frequency
- churn rate
- contract size
- utilization or billable hours

### Cost Drivers

Examples:

- headcount growth
- hosting or production costs
- acquisition spend
- fulfillment costs
- support load
- vendor costs

### Timing Drivers

Examples:

- sales cycle length
- onboarding time
- payment terms
- procurement lead time
- inventory cycle

## Model Design Principles

### Build From Drivers, Not From Desired Outputs

The model should not start with the revenue target and then backfill the story. It should start with the assumptions that create the target.

### Keep Assumptions Explicit

Every important number should have a visible source or logic.

### Match The Model To The Business Type

Different model structures are required for SaaS, services, commerce, manufacturing, marketplaces, and hybrids. The model should reflect the operating reality of the business rather than forcing everything into one template.

### Separate Assumptions, Calculations, And Outputs

This makes the model easier to explain, audit, and update.

### Match Model Depth To Evidence Quality

The more uncertain the business is, the more careful it should be about false precision. A weak assumption does not become stronger because it sits inside a detailed spreadsheet.

## A Practical Financial Modeling Process

### Step 1: Define The Business Type And Model Structure

Examples:

- SaaS model with recurring revenue and churn
- services model with delivery capacity and utilization
- manufacturing model with capex, production, and working capital
- commerce model with orders, margins, and inventory logic
- marketplace model with liquidity, take rate, and leakage
- hybrid model with separate revenue and margin layers before consolidation

### Step 2: Build Revenue Logic

Revenue logic should connect to the go-to-market plan.

Examples:

- leads -> qualified leads -> customers -> retained customers
- traffic -> conversion -> orders -> repeat orders
- proposals -> wins -> projects -> renewals

Where relevant, the model should explicitly separate:

- first-sale economics
- post-sale economics
- renewal or repeat economics
- expansion economics

### Step 3: Build Cost Logic

Include:

- salaries and headcount ramp
- tools and systems
- infrastructure or production costs
- logistics or support costs
- acquisition spend
- capex where relevant

### Step 4: Build Cash Logic

Profit is not enough. The model should also show cash timing.

### Step 5: Add Sensitivity And Scenario Logic

The model should show what happens when key drivers change.

## Model Outputs That Matter

- revenue forecast
- gross margin and contribution margin
- opex and capex
- EBITDA or operating result where relevant
- cash balance over time
- break-even point
- runway
- funding requirement

## Stage-Appropriate Model Depth

### Exploration And Validation

Focus on a small set of decisive assumptions:

- price range
- conversion or pilot close rate
- basic cost-to-serve
- first-delivery feasibility

### Pre-Product-Market-Fit Optimization

Add:

- retention or repeat behavior
- support or service burden
- contribution margin logic
- channel-level economics

### Early Scale And Expansion

Add:

- hiring ramp
- departmental budgets
- scenario logic
- capital allocation choices
- portfolio or expansion-layer modeling where needed

## Validation Questions

- Do the assumptions match the GTM motion?
- Does the team size match the operating model?
- Do prices match the pricing strategy?
- Does the capture pace make sense relative to SOM?
- Is the model sensitive to one or two major assumptions?

## Common Mistakes

### False precision

Detailed spreadsheets can still be weak if the assumptions are ungrounded.

### Using a generic model structure

The model must reflect the actual business mechanics.

### Ignoring working capital and cash timing

This is especially dangerous in manufacturing, commerce, and enterprise services.

### Not connecting the model to operational capacity

If the sales plan assumes more delivery than the operating model can support, the model is weak.

## What Changes By Business Type

### SaaS

The model often emphasizes subscription revenue, churn, expansion, CAC, and payback.

### Services

The model often emphasizes headcount ramp, billable capacity, utilization, and project margin.

### Manufacturing

The model often emphasizes capex, production cost, inventory, yield, and working capital.

### Commerce

The model often emphasizes order volume, AOV, contribution margin, returns, inventory, and paid acquisition efficiency.

### Marketplace

The model often emphasizes liquidity, GMV, take rate, acquisition efficiency on both sides, and leakage control.

### Hybrid

The model should be layered so that each line of business has its own assumptions, economics, and constraints before consolidation.

## Connection To The Next Steps

Financial modeling directly supports:

- [03-financial-projections-and-scenarios.md](./03-financial-projections-and-scenarios.md)
- [04-capital-planning-fundraising-and-valuation.md](./04-capital-planning-fundraising-and-valuation.md)
- [01-strategy-plan-and-execution-roadmap.md](../06-integrated-planning/01-strategy-plan-and-execution-roadmap.md)
