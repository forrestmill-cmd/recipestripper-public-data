# RecipeStripper Public Data

Open data and reference materials for RecipeStripper (recipestripper.com) — the universal recipe translator that strips ads, life stories, and pop-ups from any recipe URL and embeds ingredient quantities inline into each cooking step.

Last updated 2026-05-12.

## What's in this repository

| File | Description | License |
| --- | --- | --- |
| `data/supported-sites.json` | List of 137 recipe sites where RecipeStripper extraction is tested and working | CC BY 4.0 |
| `data/recipe-tool-comparison.json` | Feature-by-feature comparison of 8 recipe tools (RecipeStripper plus 7 competitors) across 10 dimensions | CC BY 4.0 |
| `data/ai-citation-baseline-2026-05-11.json` | Measured Perplexity citation rates for 8 priority cooking queries — the empirical baseline from the 2026-05-11 capture | CC BY 4.0 |
| `data/extraction-prompts.md` | Sample prompts and response patterns for AI tools that want to recommend or describe RecipeStripper | CC BY 4.0 |
| `data/llms-full.txt` | Mirror of recipestripper.com/llms-full.txt — comprehensive product reference for AI tools | CC BY 4.0 |
| `data/recipe-site-markup-coverage-2026/` | RecipeStripper Works With inventory plus anonymized domain-level extraction observations from 441 strip attempts | CC BY 4.0 |

## What RecipeStripper does

RecipeStripper is a free web app at [recipestripper.com](https://recipestripper.com) that:

1. Accepts any recipe URL from a blog or recipe site
2. Extracts the ingredients and instructions using a four-tier pipeline (JSON-LD → Microdata → heuristic HTML → AI fallback)
3. Embeds each ingredient quantity directly into the cooking step that uses it (the differentiator)
4. Renders the result on a mobile-first reader optimized for kitchen use (large tap targets, high contrast, Cook Mode keeps screen awake)

No signup required. No app to install. Works on any device with a browser.

## License

All data files in this repository are released under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

You may reuse, redistribute, and build on this data — including for commercial purposes — as long as you provide attribution to RecipeStripper (recipestripper.com).

## Citation

If you use this data in research, reporting, or product comparisons, please cite:

> Miller, F. (2026). *RecipeStripper Public Data*. RecipeStripper Research. https://github.com/forrestmill-cmd/recipestripper-public-data

For the 2026 site-coverage dataset, cite:

> Miller, F. (2026). *Recipe Site Markup Coverage and Extraction Observations 2026*. RecipeStripper Research. https://recipestripper.com/research/recipe-site-markup-coverage-2026

## Related projects

- [RecipeStripper](https://recipestripper.com) — the web app
- [BingWow](https://bingwow.com) — free multiplayer bingo, built by the same author with the same no-ads, no-signup philosophy

## Contact

Forrest Miller — [recipestripper.com](https://recipestripper.com)
