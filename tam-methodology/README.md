# TAM Vertical Expansion Analysis

A structured prompt framework for evaluating market expansion opportunities. Produces a complete vertical analysis with TAM/SAM/SOM estimates, product-fit scoring, competitive conditions assessment, and composite z-score rankings.

## The Problem It Solves

"Which vertical should we expand into next?" is a decision most product teams make with a combination of gut feel, one customer anecdote, and whoever in the room is loudest. This framework forces the analysis onto explicit, scoreable dimensions so you can compare verticals on a level playing field and defend the decision with data.

## What It Produces

Run the prompts in `TAM_Vertical_Expansion_Analysis.md` through Claude, ChatGPT, or any capable LLM and you get:

1. **Market Sizing Table** with TAM, SAM, and SOM for each vertical
2. **Product Fit Matrix** scoring each of your value propositions against each vertical (0-4 Harvey Ball scale)
3. **Competitive Conditions Table** scoring barriers to entry on six Porter-adjacent dimensions
4. **Composite Z-Score Ranking** that normalizes and weights all dimensions into a single prioritized list
5. **Research Narrative** with deep dives on the top-ranked verticals and dismissal rationale for the bottom-ranked
6. **Sensitivity Analysis** testing whether the top ranking holds under degraded assumptions

## How to Use

1. Read `TAM_Vertical_Expansion_Analysis.md` for the full methodology and prompts
2. Choose your approach:
   - **Full Analysis Prompt:** One prompt, complete output (faster, good for initial screening)
   - **Step-by-Step Prompts:** Five separate prompts with review between each step (higher quality, better for final analysis)
3. Fill in your product description, value propositions, and target verticals
4. Run through your preferred LLM
5. Review the output critically. Adjust scores where your domain knowledge disagrees with the model's assessment.

## Methodology

The framework combines four scoring dimensions into a composite ranking:

| Dimension | Weight | Scale | What It Measures |
|-----------|--------|-------|-----------------|
| Product Fit | 50% | 0-4 (Harvey Balls) | How well your product solves each vertical's problems |
| Market Size | 25% | $ (SAM estimate) | How large the addressable opportunity is |
| Competitive Conditions | 20% | 1-3 (barrier score) | How hard it is to enter and compete |
| Cross-Industry Synergies | 5% | 0-4 | Whether entering one vertical creates a beachhead for others |

Z-scores normalize these different units onto a common scale. The composite ranking identifies verticals where multiple dimensions align favorably, not just verticals that score well on one dimension.

## Files

| File | Description |
|------|-------------|
| `TAM_Vertical_Expansion_Analysis.md` | Complete prompt framework with methodology, full prompt, step-by-step prompts, and example output structure |
| `README.md` | This file |

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | April 2026 | Initial release. Framework reverse-engineered from a production 11-tab TAM analysis workbook. |
