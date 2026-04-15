# Product Decision Tools

Quantitative frameworks for product managers who need to defend decisions with numbers, not just intuition. Built from production use at industrial SaaS companies.

**Author:** Lee Hisey -- [github.com/L33Hiz33](https://github.com/L33Hiz33)
**License:** MIT

---

## What's In Here

### Business Impact Model

An Excel workbook for comparing product initiatives on a level playing field using dollar-denominated business cases. Fill in your inputs (users, adoption rate, ARPU, at-risk ARR, build cost, confidence). Get back: revenue impact, retention benefit, risk avoidance, velocity gains, sales uplift, ROI, payback period, and an auto-generated executive summary. Portfolio tab ranks everything by priority score.

**How to use it:**
1. Download `business-impact-model/Business_Impact_Model_v2.xlsx`
2. Open in Excel or Google Sheets
3. Go to the INPUTS tab, fill in the yellow cells for your initiatives
4. OUTPUTS and PORTFOLIO tabs auto-calculate
5. Copy the executive summary text from OUTPUTS column P into your deck or PRD

**When to use it:** Roadmap prioritization, executive funding requests, build-vs-buy decisions, or any time someone asks "why this feature and not that one" and you need an answer better than "it feels important."

### TAM Vertical Expansion Analysis

A structured prompt framework for evaluating which new verticals to expand into. Produces a complete market analysis with TAM/SAM/SOM estimates, Harvey Ball product-fit scoring, competitive conditions assessment, and z-score composite rankings. Designed to be run through Claude, ChatGPT, or any capable LLM.

**How to use it:**
1. Read `tam-methodology/TAM_Vertical_Expansion_Analysis.md`
2. Copy the full analysis prompt or the step-by-step prompts
3. Fill in your product description, value propositions, and target verticals
4. Run through your preferred LLM
5. Review and adjust the output (the model does the research and math, you bring the judgment)

**When to use it:** Evaluating market expansion, defending vertical prioritization to leadership, building the market sizing section of a board deck, or comparing addressable markets before committing GTM resources.

---

## Repo Structure

```
product-decision-tools/
  README.md
  LICENSE
  business-impact-model/
    README.md
    Business_Impact_Model_v2.xlsx
  tam-methodology/
    README.md
    TAM_Vertical_Expansion_Analysis.md
```

---

## Who This Is For

Product managers at B2B SaaS companies (especially industrial, vertical SaaS, and infrastructure software) who need to:

- Quantify the business case for competing initiatives
- Compare verticals for market expansion with more rigor than "it seems like a big market"
- Present prioritization rationale to engineering, leadership, and investors
- Build a repeatable decision-making process that improves over time

---

## Philosophy

These tools are conversation starters, not oracles. The Business Impact Model forces you to make assumptions visible and comparable. The TAM framework forces you to score verticals on explicit dimensions rather than gut feel. Both tools are designed to be wrong in useful ways: when the output surprises you, that's the signal to interrogate your assumptions, not to dismiss the tool.

Numbers guide discussion. They don't replace judgment.

---

## Contributing

Pull requests welcome. Particularly interested in:

- Additional frameworks (competitive analysis, pricing models, retention scoring)
- Improvements to the TAM prompt for specific verticals or go-to-market strategies
- Google Sheets version of the Business Impact Model
- Integrations with BI tools or product analytics platforms

---

## License

MIT -- see [LICENSE](LICENSE)

---

## About

Built by [Lee Hisey](https://github.com/L33Hiz33), a product manager with 15+ years in industrial SaaS and AI/ML product development. These tools were built and refined during real product decisions at real companies, not as academic exercises.
