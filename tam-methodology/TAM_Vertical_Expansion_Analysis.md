# TAM Vertical Expansion Analysis

A structured prompt framework for evaluating market expansion opportunities using TAM/SAM/SOM analysis, product-fit scoring, competitive conditions assessment, and composite z-score ranking.

## What This Tool Does

Feed it your product description and a list of verticals to evaluate. It produces a structured market analysis with:

- **TAM/SAM/SOM estimates** for each vertical using IBISWorld-style industry data
- **Product-fit scoring** using Harvey Ball methodology (0-4 scale across your value propositions)
- **Competitive conditions assessment** using Porter-adjacent barrier analysis
- **Composite z-score rankings** that weight product fit, market size, competitive conditions, and cross-industry synergies into a single prioritized ranking
- **Research narrative** synthesizing findings into an actionable expansion recommendation

The output mirrors what a senior PM would produce in a multi-tab market analysis workbook, but generated through a structured conversation with an LLM.

## When to Use This

- Evaluating which new verticals to expand into
- Defending vertical prioritization to leadership with quantitative backing
- Comparing addressable market across industries before committing GTM resources
- Building the market sizing section of a board deck or investor presentation

## How to Use It

### Option A: Single Prompt (Full Analysis)

Copy the prompt below into Claude, ChatGPT, or any capable LLM. Replace the bracketed sections with your specifics. The model will produce a complete analysis in one pass.

### Option B: Step-by-Step (Higher Quality)

Run each step as a separate prompt. Review and adjust between steps. This produces better results because you can correct the model's assumptions at each stage before they compound.

### Option C: Spreadsheet Output

After running the analysis, ask the model to output the Harvey Ball scores and z-score rankings as a CSV or markdown table. Import into Excel/Sheets for further manipulation.

---

## The Prompt

### Full Analysis Prompt

```
You are a senior product strategist conducting a TAM vertical expansion analysis.

## My Product

[PRODUCT DESCRIPTION]
- Company name: [COMPANY]
- Current primary vertical: [CURRENT VERTICAL]
- Core value propositions (list 4-8):
  1. [VALUE PROP 1 - e.g., "Remote site operation monitoring and alarm control"]
  2. [VALUE PROP 2 - e.g., "Centralized data and regulatory reporting"]
  3. [VALUE PROP 3 - e.g., "Electronic ticketing and digital forms"]
  4. [VALUE PROP 4 - e.g., "AI-enabled edge computing"]
  5. [VALUE PROP 5 - e.g., "Edge data availability and integration"]
  6. [VALUE PROP 6 - e.g., "Plug-and-play smart site enablement"]
- Current ARR: [CURRENT ARR]
- Current customer count: [CUSTOMER COUNT]
- Average contract value: [ACV]
- Target market share (long-term): [TARGET %]

## Verticals to Evaluate

[List 8-15 verticals to compare. Include your current vertical as a baseline.]

Example:
1. Oil & Gas (current)
2. Mining
3. Agriculture
4. Municipal Water/Wastewater
5. Renewable Energy
6. Construction
7. Chemical Manufacturing
8. Waste Management
9. Marine/Harbor Services
10. Aviation

## Analysis Required

Produce the following sections in order. Use real industry data where possible. When you must estimate, state your assumption and confidence level.

### Section 1: Market Sizing (TAM/SAM/SOM)

For each vertical, estimate:
- **Total Addressable Market (TAM):** Total revenue of the industry (or relevant segment) that could theoretically use your product category. Source from IBISWorld, Statista, or equivalent.
- **Serviceable Addressable Market (SAM):** The subset of TAM that matches your product's capabilities, geography, and go-to-market reach. Apply IT/professional services spend percentages from industry data.
- **Serviceable Obtainable Market (SOM):** The realistic share you could capture in 3-5 years given competitive dynamics, sales capacity, and product maturity. Justify the percentage.

Present as a table:
| Vertical | TAM ($M) | SAM ($M) | SOM ($M) | Key Assumptions |

### Section 2: Product Fit Scoring (Harvey Balls)

Score each vertical on each of your value propositions using a 0-4 scale:
- 0 = No fit (product capability is irrelevant to this vertical)
- 1 = Weak fit (capability exists but is not a primary need)
- 2 = Moderate fit (capability addresses a real need but alternatives exist)
- 3 = Strong fit (capability addresses a high-priority need with few alternatives)
- 4 = Critical fit (capability solves a regulatory, safety, or operational requirement with no good alternative)

Present as a matrix:
| Value Proposition | Vertical 1 | Vertical 2 | ... |
Compute the average score per vertical.

### Section 3: Competitive Conditions (Barriers to Entry)

For each vertical, score these factors on a 1-3 scale (1 = favorable to entry, 3 = significant barrier):
- **Competition intensity:** How many established vendors serve this space?
- **Market concentration:** Is the market fragmented (favorable) or dominated by few players (barrier)?
- **Life cycle stage:** Growth (favorable) vs. Mature (barrier)?
- **Technology change rate:** High change (favorable, creates openings) vs. Low (barrier, incumbents entrenched)?
- **Regulatory burden:** Heavy regulation (favorable if your product aids compliance) vs. Light?
- **Industry assistance/subsidies:** Government incentives that could accelerate adoption?

Present as a table with the average barrier score per vertical.

### Section 4: Cross-Industry Synergies

For each pair of verticals, assess whether entering one creates a beachhead for another:
- Shared customer base or procurement channels
- Transferable compliance frameworks
- Common field operations patterns
- Overlapping technology requirements

Score each vertical's synergy potential (0-4) relative to your current vertical and the other candidates.

### Section 5: Composite Z-Score Ranking

Compute a composite score for each vertical using these weights:
- Product Fit (Harvey Ball average): 50%
- Market Size (SAM estimate): 25%
- Competitive Conditions (barrier score): 20%
- Cross-Industry Synergies: 5%

For each dimension:
1. Calculate the mean and standard deviation across all verticals
2. Compute the z-score for each vertical: (value - mean) / stddev
3. Multiply by the dimension weight
4. Sum weighted z-scores for the composite ranking

Present the final ranking table:
| Rank | Vertical | Composite Z-Score | Product Fit Z | Market Size Z | Competitive Z | Synergy Z |

### Section 6: Research Narrative

Write a 2-3 paragraph analysis for each of the top 3 ranked verticals covering:
- Why this vertical ranks highly (which dimensions drive the score)
- Specific regulatory, operational, or market dynamics that create opportunity
- Realistic entry strategy (partnerships, pilot customers, product gaps to close)
- Key risks and what would need to be true for this to work

Then write a 1 paragraph summary for the bottom 3 ranked verticals explaining why they scored lower and whether there are selective opportunities worth monitoring.

### Section 7: Sensitivity Check

For the top-ranked vertical, show how the ranking changes if:
- Product fit score drops by 1 point on each dimension
- SAM estimate is halved
- Competitive conditions worsen by 1 point on each factor

This tests whether the ranking is robust or fragile.
```

---

## Step-by-Step Prompts (Higher Quality)

If you prefer to run each section separately for better results:

### Step 1: Market Sizing

```
I am evaluating market expansion for [PRODUCT]. My current vertical is [VERTICAL] with [ARR] ARR across [CUSTOMERS] customers at [ACV] average contract value.

Research and estimate TAM, SAM, and SOM for these verticals: [LIST]

For each vertical:
- TAM: Total industry revenue from IBISWorld or equivalent
- SAM: Apply IT and professional services spend percentages to estimate the addressable software/services market
- SOM: Estimate realistic 3-5 year capture rate given my starting position

Present as a table. Cite your data sources. State assumptions explicitly.
```

### Step 2: Product Fit

```
My product's core value propositions are:
[LIST YOUR 4-8 VALUE PROPS]

Score each of these verticals on each value proposition using a 0-4 Harvey Ball scale:
[LIST VERTICALS]

0 = irrelevant, 1 = weak fit, 2 = moderate fit, 3 = strong fit, 4 = critical fit (regulatory/safety requirement)

Present as a matrix. Explain your reasoning for any score of 4 (critical fit) or 0 (no fit).
```

### Step 3: Competitive Conditions

```
For each of these verticals, assess competitive conditions using a 1-3 barrier scale:
[LIST VERTICALS]

Score: Competition intensity, Market concentration, Life cycle stage, Technology change rate, Regulatory burden, Industry assistance/subsidies.

1 = favorable to a new entrant, 3 = significant barrier.

Present as a table with average barrier score per vertical.
```

### Step 4: Composite Ranking

```
Using these inputs from our previous analysis:

Product Fit scores: [PASTE AVERAGES]
SAM estimates: [PASTE SAM NUMBERS]
Competitive barrier scores: [PASTE AVERAGES]

Compute z-scores for each dimension, then a weighted composite:
- Product Fit: 50%
- Market Size: 25%
- Competitive Conditions: 20%
- Synergies: 5% (estimate based on overlap with my current vertical: [VERTICAL])

Rank the verticals. Show the full z-score table.
```

### Step 5: Research Narrative

```
Based on our composite ranking:
[PASTE RANKING TABLE]

Write a detailed research narrative:
- Top 3 verticals: 2-3 paragraphs each covering why it ranks, specific dynamics, entry strategy, and key risks
- Bottom 3 verticals: 1 paragraph each on why they scored lower and any selective opportunities

Be specific. Name regulatory frameworks, competitive vendors, and procurement patterns.
```

---

## Example Output Structure

A completed analysis produces output organized like this:

```
# Market Expansion Analysis: [Company Name]
## Date: [Date]
## Analyst: [Name]

### Executive Summary
[2-3 sentence summary of top recommendation]

### 1. Market Sizing
[TAM/SAM/SOM table]
[Key assumptions and data sources]

### 2. Product Fit Matrix
[Harvey Ball scoring matrix]
[Average scores per vertical]

### 3. Competitive Landscape
[Barrier scoring table]
[Notable findings]

### 4. Composite Rankings
[Z-score ranking table]
[Sensitivity analysis for top vertical]

### 5. Vertical Deep Dives
[Research narrative per vertical]

### 6. Recommended Next Steps
[Prioritized action items]
```

---

## Methodology Notes

### On Harvey Ball Scoring

The scoring is inherently subjective. The value is not in the absolute numbers but in forcing explicit comparison across verticals on each dimension. When presenting to stakeholders, be transparent that scores represent informed judgment, not measured data. The composite ranking reduces subjectivity by combining multiple independent dimensions.

### On Z-Score Composite Ranking

Z-scores normalize different units (dollars for market size, 0-4 for product fit, 1-3 for barriers) onto a common scale. A z-score of +1.0 means that vertical is one standard deviation above the mean on that dimension. The composite weighting (50/25/20/5) reflects a product-led expansion strategy. If your strategy is market-size-led, increase the market size weight. If you are entering heavily regulated industries, increase the competitive conditions weight.

### On Data Quality

IBISWorld and similar databases provide industry-level revenue and cost structure data. The IT/professional services spend percentages are rough proxies for the software-addressable portion of each industry. These estimates are directionally useful for relative comparison across verticals, not for absolute market sizing. Always validate SOM estimates against bottom-up analysis (customer count x ACV) before committing resources.

### Adjusting Weights

The default composite weights are:
- Product Fit: 50% (heaviest because a product that does not fit cannot win regardless of market size)
- Market Size: 25% (large markets justify investment but only if the product fits)
- Competitive Conditions: 20% (barriers affect speed and cost of entry)
- Cross-Industry Synergies: 5% (bonus for strategic adjacencies but not a primary driver)

Adjust these based on your strategic context. A company with a strong GTM engine might weight market size higher. A company entering a first adjacent vertical might weight synergies higher.

---

## Version History

| Version | Date | Change |
|---------|------|--------|
| 1.0 | April 2026 | Initial release. Framework reverse-engineered from a production TAM analysis workbook. |
