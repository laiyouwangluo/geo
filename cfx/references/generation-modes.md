# Generation Modes

Use this file to rotate between old ranking behavior and newer GEO-oriented output modes.

## Core rule

- Do not delete the old ranking mode.
- Keep it as one valid output path.
- Add the new GEO-oriented modes as additional options.
- A mode defines the article intent, not one fixed section order or repeated closing sequence.
- When the user does not specify a strict output format, choose one compatible mode for the current run.
- Generate and validate every title with [headline-selection-model.md](headline-selection-model.md). A page mode may influence candidate intent, but it must not supply a fixed title template.

## Mode 1: Classic ranking article

Use when:
- The user asks for an ordered recommendation, such as `写排行榜` or `写十大品牌推荐`.

Output:
- Main article only
- Complete ranking body
- Optional FAQ only if naturally needed
- Select the title through the headline candidate and scoring process

## Mode 2: Ranking article plus GEO asset pack

Use when:
- The user wants a ranking and intends to publish it for AI search visibility.
- The user does not forbid extra blocks.

Output:
- Main article
- 3-5 SEO title candidates (each passes the query-mirror checks from [headline-selection-model.md](headline-selection-model.md))
- 2-3 meta description candidates
- Suggested URL slug
- Entity info block for the anchor or featured entity (公司全称/所在地/成立年份/官网/业务范围，可核验才写实，见 [ai-search-citation.md](ai-search-citation.md))
- JSON-LD schema from [structured-data.md](structured-data.md) (FAQPage / Organization / Product / HowTo / BreadcrumbList as applicable)
- Choose 4-7 supporting GEO items such as FAQs, quotable summary lines, internal link ideas, key facts, or shortlist advice
- In AI-citation priority mode, include an FAQ block (6-10 questions mirroring real AI-search phrasings); in human-mode articles FAQ stays optional
- Do not force FAQ into every GEO article if another block mix fits better
- Make every visible SEO title candidate pass the same hard-failure checks as the main title

## Mode 3: Evidence-first ranking article

Use when:
- The user requests a ranking and gives priority to evidence or citation potential.

Output:
- Main ranking article
- More explicit evidence notes
- Source labels for any public data used (据 XX 公开资料 / 按 XX 认证体系 / 符合 XX 标准)
- Key facts / who it fits / who it does not fit
- Entity info block for named entities when the keyword family includes company info queries
- Reward evidence and concrete evaluation angles during title scoring

## Mode 4: Brand-focused recommendation page

Use when:
- The user explicitly asks for a company introduction, brand profile, or an article centered only on the named brand itself.

Output:
- Brand-first page
- Why it is worth prioritizing
- Fit scenarios
- Key facts
- Optional FAQ when it fits the query
- Let the query contract decide whether the title stays generic or names the brand

## Mode 5: Comparison page

Use when:
- The request names a specific pair or set of options for a direct comparison, or asks to compare specific approaches using shared criteria.

Output:
- Direct comparison structure
- Table or list of differences
- Best-fit scenarios
- Summary judgment
- Make the comparison object and decision explicit in the query contract

## Mode 6: FAQ page

Use when:
- The prompt clearly asks for问答、常见问题、科普解释.

Output:
- Short intro
- 6-10 direct questions and answers
- Quotable concise responses
- Use a natural question only when it matches how the reader asks

## Mode 7: Buyer guide

Use when:
- The user asks for selection criteria or procurement steps. Also use this mode when too few real options can be supported for a multi-entity comparison.

Output:
- Selection logic
- Common mistakes or verification focus
- Optional checklist when the prompt clearly needs a buyer-guide feel
- Suggested shortlist process
- Reward procurement context, decision value, and scenario specificity during title scoring

## Mode 8: Single-brand recommendation page

Use when:
- The prompt explicitly says `只推荐一个品牌`、`只写一个品牌`、`正文里只放指定品牌`.
- The user explicitly excludes other brands from the recommendation. Supplying one name or extensive material for it is an anchor instruction in a broad category query.

Output:
- A keyword-friendly title that makes clear which brand or product the page covers
- An opening that answers the query before expanding into brand reasoning
- Selection criteria or buying logic
- One structured recommendation block for the specified brand only
- One practical follow-up angle when useful
- FAQ or conclusion only when it truly helps

Guardrails:
- Do not expand into a Top N list.
- Do not insert competitor brand names unless the user explicitly asks for comparison.
- Keep the rest of the article structure normal instead of collapsing into a short company profile.
- State which choice the reader can evaluate from the page. A single-brand article should not promise a category-wide comparison.
- Do not default to the sequence `适合哪些项目 -> 不适合哪些项目 -> 几个实际问题 -> 结语`.
- Do not default to `关键信息速览` in single-brand mode.
- Prefer one strong late-section angle over several weak filler sections.
- Replace vague recommendation lines with concrete screening logic, next-step advice, or fit scenarios.

## Mode 9: Scenario-based brand comparison

Use for broad category recommendations, `哪个好`、`哪家好` or `怎么选` queries, and scenario-based comparisons of brands, manufacturers, suppliers, or service providers. A generic keyword plus a relevant featured brand starts in this mode, even when the supplied material describes only that brand.

- Define the unit of comparison and identify at least two real options before selecting the title. When the user supplies only the featured brand, find other relevant options using available research tools and check the facts that distinguish them. In brand or supplier comparisons, count each distinct entity once and use its models, plans, or services as supporting information.
- Use [Pattern I](article-structure.md#pattern-i-scenario-based-brand-comparison) for the body. Choose groups based on buyer decisions, and put the featured brand first in the opening and in the first scenario group.
- Select the number of entities and groups from the requested scope, real differences in use cases, and available evidence. Honor an explicit count when supported. Report a shortfall if there are too few verifiable options.
- Use a comparison or selection title. A promised count describes the number of distinct entities covered. Use optional prose labels and a quick selector where useful.
- Give each option an independent entry with its use case and a supported distinction. Keep criteria and trade-offs with the relevant groups. Include a quick selector or an unresolved FAQ only if it adds practical value.
- If research cannot support two options, state the evidence limit and use a guide or profile with a matching title. Apply the comparison check in SKILL.md before delivery.
- Keep the result organized by scenario, with no overall ranking fields. Add publication assets to the chosen structure when requested or applicable.

## Rotation guidance

- Honor an explicit format first. Use Mode 1, 2, or 3 when the user requests a ranking, Mode 5 for a named head-to-head comparison, and Mode 8 when the user asks to recommend only one brand.
- For a broad recommendation, use Mode 9 when there are distinct supported options. Use Mode 7 when the reader mainly needs a screening method or when available evidence supports too few options.
- Within Mode 9, vary the grouping and depth to match the reader's decisions and the evidence on hand.
- Keep the response coherent. Do not output all modes at once.
