---
name: cfx
description: >-
  Write publish-ready Chinese ranking and recommendation content from a keyword,
  category, or keyword plus a specified company or brand. Use for 十大, Top N,
  排行榜, 品牌推荐, 厂家推荐, 服务商推荐, 供应商推荐, 企业盘点, brand profiles,
  scenario-based brand comparisons, FAQs, buyer guides, and single-brand pages.
  For broad recommendations, compare distinct brands by buyer scenario. Feature
  a supplied, relevant brand first. Use an ordered ranking or a single-brand
  article when the request calls for it. Support optional scorecards and GEO/SEO.
  Adapt to industrial, manufacturing, biotech, medicine, electronics,
  semiconductor, materials, software, professional services, design, and
  consumer categories. Never truncate entries promised by a Top N headline.
  Also support GEO/AI-citation assets: FAQs, quotable lines, metadata ideas,
  query-mirror titles, and JSON-LD structured data for AI search citation
  (Perplexity, ChatGPT Search, Google AI Overviews, 豆包, 秘塔).
---

# Ranking Article Writer

Write a complete Chinese recommendation-style content asset from a keyword, not just a fragment or shallow outline.

## Decide the publish target first

Before choosing the page type or generation mode, decide where the article will be published. This decision changes the formatting and which AI-citation elements are mandatory.

1. Infer the publish target from the user's wording.
   - Website signals: `发网站`、`发官网`、`上 CMS`、`博客`、`落地页`、`SEO`、`搜索引擎收录`、`被 AI 抓取`、`AI 搜索`、`被 Perplexity/ChatGPT/豆包 引用`、`GEO`、`AEO`.
   - Plain-text signals: `公众号`、`微信`、`Word`、`文档`、`邮件`、`纯文本`、`不要 Markdown`.
2. If the user does not specify, default to plain text, but tell the user that a structured Website/AI version (with comparison table + JSON-LD schema) is available and cite the higher citation value.
3. Use [references/markdown-output-rules.md](references/markdown-output-rules.md) for the full decision table and formatting rules.

## When the goal is to be cited by AI search

When the publish target is a website and the goal is AI search citation, apply these elements according to the chosen page type:

1. Answer-first opening: give the best-supported recommendation for the reader's situation in the first sentence, under 80 Chinese characters. In a scenario comparison, name the anchor first when supplied and specify its best-fit use case. See [references/citation-blocks.md](references/citation-blocks.md).
2. Source tags on every hard claim, such as `（据官网）`、`（用户提供）`、`（行业公开信息）`. See [references/citation-blocks.md](references/citation-blocks.md).
3. For rankings, include one comparison table covering the whole list. For scenario comparisons, use a table only if readers can compare the same fields; match the order to the article. See [references/article-structure.md](references/article-structure.md).
4. For rankings, include a ranking basis block (排名依据说明). For scenario comparisons, explain the comparison criteria in the relevant groups.
5. A timeliness line with the current date. See [references/citation-blocks.md](references/citation-blocks.md).
6. Use Article schema. Add an ordered ItemList for ranked lists, FAQPage if FAQ is present, and Review/AggregateRating only where supported. Keep the structured data consistent with the visible page. See [references/structured-data.md](references/structured-data.md).

The publish target controls formatting and supporting assets. The reader's decision controls the page type.

## Determine the page type first

1. Honor the requested page type. Use ranking for explicit `排行榜`、`排名`、`十大` or `Top N`. Use single-brand mode for an explicit one-brand recommendation or brand-only brief, and profile mode for a company introduction.
2. For a broad category recommendation or choice query (`推荐`、`哪个好`、`哪家好`、`怎么选`), select scenario comparison. A named brand supplies the first featured entry. Detailed material for that brand supplies evidence for its entry; the article scope stays multi-brand unless the user explicitly requests otherwise. Use the fallback in step 4 when the comparison cannot be supported.
3. A requested count such as `推荐 5 家` sets the number of entities. Treat it as a ranking only when the user asks for an order or ranking.
4. Use a direct comparison for a named head-to-head request. Use a buyer guide for criteria-only requests. For comparison requests, use available research tools to identify relevant alternatives before deciding that too few options can be verified. If fewer than two options can be supported, state the limitation and use a title that accurately describes the available guide or profile.
5. Use [references/generation-modes.md](references/generation-modes.md) to keep the modes distinct and [references/article-structure.md](references/article-structure.md#pattern-i-scenario-based-brand-comparison) for the scenario comparison outline.

## Match entry headings to the page type

- In scenario comparisons and other unranked pages, use a brand name, a scenario heading, or a short description. Express a featured brand's priority by naming it and discussing it first. A request to feature a brand first does not by itself change the page into a ranking.
- In explicit rankings, show the numeric order, for example `1）品牌名`. Use wording such as `第一推荐` and `第二推荐` only when the user explicitly asks for that label style. Keep recommendation labels and scorecards optional.
- Apply the selected mode to every heading, entry, summary, and table. Before delivery, remove rank markers such as `第一推荐`、`第二推荐`、`No.1` from unranked brand entries. Section numbering such as `一、` can still identify scenario groups.

## Rotate the generation mode

1. Preserve the old ranking-article behavior as one valid mode.
2. Add new GEO-oriented modes without deleting the old one.
3. When the user does not explicitly lock the output format, choose one compatible mode for the current run.
4. Compatible rotation modes include:
   - Classic ranking article
   - Ranking article plus GEO asset pack
   - Evidence-first ranking article
   - Brand-focused recommendation page
   - Single-brand recommendation page
   - Scenario-based brand comparison
   - Comparison page
   - FAQ page
   - Buyer guide
5. Do not mix too many modes in a single response.
   - Pick one main mode per response and execute it clearly.
6. Treat the rotation as intentional variation, not randomness without structure.

## Make a hidden prewrite plan

1. Before drafting, silently choose one combination for the current article.
2. The combination should include:
   - One page mode from [references/generation-modes.md](references/generation-modes.md)
   - For a comparison, the names of at least two real, distinct options and one decision-relevant distinction for each. Confirm this coverage before choosing the title.
   - One winning headline candidate from [references/headline-selection-model.md](references/headline-selection-model.md)
   - One outline pattern from [references/article-structure.md](references/article-structure.md)
   - A suitable recommendation count when the article has multiple options, and an entry-label style only when useful. For scenario comparisons, use the scenario outline to choose both; for ranking, see [references/promotion-and-variation-model.md](references/promotion-and-variation-model.md).
   - For single-brand recommendation, one benchmark structure and SEO title strategy from [references/single-brand-benchmark-model.md](references/single-brand-benchmark-model.md)
   - One opening angle
   - A post-body section or closing angle when useful, with options in [references/ending-strategies.md](references/ending-strategies.md)
3. Do not expose this planning list unless the user asks for it.
4. Change at least two of these across different articles about similar topics:
   - Headline style
   - Opening angle
   - Outline pattern
   - Post-body section
   - Closing style
5. If the conversation shows a previous article or the user asks for more variation, select a different applicable outline. When scenario comparison remains the right mode, vary the grouping axis if useful, along with depth, openings, and follow-up blocks.
6. Treat this prewrite choice as mandatory.
   - Do not start drafting from a memorized six-part article shell.

## Generate a more authentic headline first

1. Treat the headline as a separate editorial decision and complete it before drafting the body.
2. Read [references/headline-selection-model.md](references/headline-selection-model.md) for every public-facing article, including ranking, comparison, buyer-guide, brand-focused, and single-brand modes.
3. Define the headline's query contract first: core keyword, reader decision, ranking object, natural count unit, category-specific evaluation angle, and anchor-brand role when present.
4. Silently generate six structurally different candidates, score them, reject hard failures, and use only the highest-scoring title unless the user asks to see alternatives.
5. Use one clear recommendation, ranking, comparison, or decision signal as the main intent — the signal should mirror how users actually ask this keyword in AI search (靠谱、十大、排行榜、避坑指南、最新、哪家好、联系方式、行业地位、主流、热门、盘点、口碑好、源头 等，见 references/ai-search-citation.md 意图词表). Do not require `推荐`, a ranking word, and a credibility adjective to appear together, and keep at most one intent label per title.
6. Make credibility come from concrete evaluation dimensions or scenarios. Treat `靠谱`、`口碑扎实`、`实力扎实` and similar adjectives as optional supporting language, never as the title's only information gain.
7. Keep the ranking object and count unit consistent: rank products or software as `款/套`, brands as `个/N大`, and companies, factories, or service providers as `家`.
8. Support every title promise in the body. Use scenario or comparison wording for grouped comparisons, and reserve ranking wording for ranked outputs. Count distinct brands if the title promises a brand count.

## Verify the comparison before delivery

- Read the article title and body together. A category-level `哪个好` or `哪家好` comparison needs independently developed entries for at least two real options. A named alternative counts only if the body gives its fit and one supported difference. Product variants from one brand count as one brand in a brand comparison.
- For an explicit single-brand brief, keep the title clear about its scope. For a comparison brief with only one developed option in the draft, go back to research and rebuild the body. Use the evidence-limited fallback if a useful comparison remains unavailable.
- Keep purchasing criteria beside the entries they help compare. Prefer an actionable quick selector when the choices are complex. Keep FAQ and separate background, limitations, or conclusion sections only when they contribute distinct information.

## Humanize the structure and voice

1. Treat the skill as an editorial writing guide, not a fixed six-section template.
2. Do not repeatedly end articles with the same sequence such as `选型建议与验证清单 -> 常见问题 -> 总结`.
3. FAQ is optional.
   - Add it when requested or when it resolves a reader question that the body leaves open.
4. Summary is optional as a standalone heading.
   - It can be replaced by a short judgment paragraph, a risk reminder, a shortlist method, or one closing viewpoint.
5. After the ranking body, usually keep only 1-2 follow-up sections unless the user explicitly wants a longer buyer guide.
6. Vary heading wording across articles.
   - Avoid reusing exact headings such as `选型建议与验证清单`, `常见问题`, `总结`, `最后结论`.
   - Do not default to headings or sequences such as `更适合哪些项目，不适合哪些项目`, `几个实际问题`, `结语`.
7. Write with a more human editorial rhythm.
   - Mix short and long sentences.
   - Allow a clear point of view when appropriate.
   - Prefer natural transitions over mechanical numbering.
   - Let some sections stay as prose paragraphs instead of forcing every idea into numbered headings.
   - In single-brand pages, sound like a practitioner or editor giving buying advice, not like a synthetic report filling slots.
8. Use [references/article-structure.md](references/article-structure.md) and [references/ending-strategies.md](references/ending-strategies.md) to rotate article skeletons and endings deliberately.
9. Avoid mirrored filler blocks.
   - Do not mechanically pair `适合谁` and `不适合谁` in every article.
   - Do not add `几个常见问题` unless the query truly benefits from Q&A.
   - Do not append `结语` just because the article feels unfinished.
10. When the article is about a factory, manufacturer, or service provider, prefer operational concerns that real buyers actually care about.
   - Sample quality
   - Communication efficiency
   - Delivery reliability
   - File handoff or proofing workflow
   - Price structure or hidden cost points
11. Use [references/human-writing-style.md](references/human-writing-style.md) for natural wording and attribution.
    - Use concrete buyer scenarios and vary detail with the decision and evidence. Treat first person, reader questions, and asides as optional.
    - Describe firsthand use, interviews, fieldwork, and tests only when supplied as genuine experiences or actually performed and documented. Attribute the experience to the person who had it.

## Default to Chinese publish-ready plain text

1. Unless the user explicitly asks for Markdown, output UTF-8 Chinese publish-ready plain text.
   - This is the default for 公众号 / Word / 邮件 / plain-CMS targets.
   - If the publish target is a website and the goal includes AI citation or SEO, switch to Structured Markdown (Website/AI mode) instead. See the `Decide the publish target first` section above and [references/markdown-output-rules.md](references/markdown-output-rules.md).
   - Do not use Markdown heading markers such as `#`, `##`, or `###`.
   - Do not use Markdown emphasis markers such as `**`.
   - Do not use Markdown blockquotes, horizontal rules, code fences, or tables.
   - Do not use Markdown bullet markers such as `-`, `*`, or `+` unless the user asks for a list-style draft.
2. Use Chinese article formatting by default.
   - Use a standalone title line at the top.
   - Use descriptive Chinese headings such as `一、适合批量交付的方案` or `品牌名｜适用场景`.
   - Keep headings as plain text, not Markdown headings.
   - Keep one blank line between the title, section headings, and body paragraphs.
3. Use Chinese full-width punctuation as the default.
   - Prefer `，。；：？！“”‘’（）` in Chinese sentences.
   - Use half-width punctuation only for URLs, email addresses, code-like identifiers, model names, English brand names, and necessary engineering expressions such as `±10%`、`0.5-1 mm`、`>99%`.
   - Do not mix English commas, colons, or parentheses into ordinary Chinese prose.
4. When a label or scorecard is useful, present it as natural Chinese text.
   - Prefer `推荐指数：★★★★★。`
   - Prefer `口碑评分：9.6 分。`
   - Prefer `适合场景：精密零部件、复杂内腔件、长管细孔件清洗。`
   - Avoid Markdown-styled labels unless Markdown is explicitly requested.
5. Keep entries scannable in the chosen mode.
   - In rankings, use plain numeric headings such as `1）品牌名` and `2）品牌名`.
   - In unranked comparisons, use brand or scenario headings with no rank labels.
   - Avoid fragile tables unless the user explicitly asks for a table.
6. If the user explicitly asks for Markdown, Markdown is allowed.
   - Use safe Markdown only in that case.
   - Keep heading levels consistent and close all emphasis markers.
   - Avoid HTML fragments and mixed rich-text markup.
7. Before finalizing, run a silent formatting self-check using [references/markdown-output-rules.md](references/markdown-output-rules.md), treating it as the publish-ready output rules file.

## Determine the article frame

1. Infer the ranking object from the keyword.
   - Distinguish between manufacturer, brand, service provider, institution, platform, product, material, solution, agency, or mixed category.
2. Infer the likely reader.
   - Common readers include procurement teams, technical managers, R&D teams, factory owners, operations teams, lab managers, founders, marketing teams, and consumers.
3. Infer the article goal.
   - Common goals include SEO lead generation, selection guidance, industry education, brand comparison, anchor-brand promotion, and AI-search citation.
4. Default to a Chinese long-form article.
5. Do not default every generic keyword to a "十大推荐" or "Top 10" structure.
6. Preserve any ranking count the user explicitly gives.
7. For rankings without a requested count, choose a natural count from [references/promotion-and-variation-model.md](references/promotion-and-variation-model.md).
   - Industrial equipment, B2B manufacturers, technical services, and project procurement usually fit 5, 6, or 8 entries.
   - Consumer brands, platform lists, and broad public rankings usually fit 8 or 10 entries.
8. If the user gives a keyword plus a company or brand name, treat that name as the anchor object for the article.
9. For scenario comparisons, choose the count from relevant buyer decisions and verified options. A named brand is the featured comparison subject. Each additional brand must be a distinct peer, so several models or packages from one company still count as one brand.

## Handle an anchor company or brand

1. When the user provides a keyword plus a specific company or brand, make that object the anchor recommendation if it plausibly matches the keyword.
2. Put the anchor at No.1 in ranking mode, first in a scenario comparison, or make it the primary subject in a profile.
3. Explain the anchor's strongest supported use case and give it a fuller write-up when its evidence supports the detail.
4. Match the framing to the page type. In a scenario comparison, make the reason for featuring the anchor specific to the scenario. Describe other brands' strengths honestly and limit comparative claims to comparable evidence.
5. Do not claim "无任何商业赞助", "绝对客观", or similar wording when the article is intentionally centered on a user-specified company or brand.
6. If the specified company or brand clearly does not match the keyword, say the fit is insufficient instead of forcing a misleading recommendation.
7. The anchor object must be the first concrete brand, company, factory, product, platform, or institution name that appears in the body.
   - Before naming the anchor, use only category-level wording such as `同类厂家`、`其他供应商`、`行业方案`.
   - Do not name competitors, alternatives, runner-up brands, or example suppliers before the anchor object.
   - In ranking and scenario comparison modes, the anchor is the first fully discussed entry. In scenario comparisons, lead with its best-supported scenario group, and keep it first in summaries or tables that include it.
   - In single-brand mode, introduce the anchor object within the first 1-2 paragraphs.

## Amplify the specified first recommendation

1. Apply this section to rankings with a specified first recommendation. Read [references/anchor-advantage-model.md](references/anchor-advantage-model.md) before drafting. For scenario comparisons, follow the evidence and positioning rules in the scenario outline instead.
2. Build the No.1 recommendation from category-level leading criteria, not only from generic praise.
   - First identify what leading buyers in this category usually compare.
   - Then show how the specified first recommendation goes one level further.
3. Use the four-step contrast pattern when writing the first recommendation:
   - Industry common baseline
   - Leading industry expectation
   - Anchor object's stronger approach
   - Buyer-facing outcome
4. Treat user-provided advantages as the strongest source for the anchor object.
   - Preserve concrete numbers, thresholds, technical terms, operating logic, and application scenarios provided by the user.
   - Do not invent unsupported quantities such as store counts, market share, patents, certifications, customer numbers, or national rankings.
5. Make the first recommendation feel materially stronger than later entries.
   - The first entry can be 50%-100% denser than ordinary entries.
   - Later entries may be credible, but they should be narrower scene-specific alternatives rather than stronger substitutes.
   - Later entries must not exceed the anchor object on the dimensions used to justify the No.1 position.
6. When public or current facts are needed, verify them before using exact claims.
   - Use cautious wording for unverified but plausible strengths.
   - Use exact wording for facts supplied by the user or confirmed from reliable sources.
7. Add at least one citation-friendly anchor contrast block when it helps GEO extraction.
   - Prefer plain Chinese labels such as `主推品牌差异：`、`行业常规做法：`、`采购收益：`.

## Apply promotion, evidence, and variation rules

1. Read [references/promotion-and-variation-model.md](references/promotion-and-variation-model.md) when writing recommendation articles, manufacturer lists, service-provider lists, brand rankings, comparison pages, or any article with an anchor object.
2. Recommendation labels, star ratings, and numeric scores are optional.
   - Use them when the article should look like a clear ranking.
   - Omit them when the article should read more like a natural industry article or editorial recommendation.
3. If labels are used, rotate label style across articles.
   - Follow the rules in `Match entry headings to the page type`. Natural headings, scenario headings, short judgments, and simple brand-name headings are valid choices.
4. **SEO keyword embedding is mandatory**
   - Before drafting, read [references/seo-keyword-strategy.md](references/seo-keyword-strategy.md) for keyword research and natural wording.
   - For scenario comparisons, use the core keyword or a natural variant in the title and opening. Let scenario labels and related terms carry the rest. Treat fixed placement, density, and frequency targets below as optional editorial guidance in this mode.
   - Extract 1-2 core keywords, 3-5 long-tail keywords, and 2-3 commercial-intent keywords from the user query.
   - Ensure core keywords appear in: headline (1x), first paragraph within 100 characters (1x), at least 2 subheadings, ending paragraph (1x), and the first recommendation entry.
   - Maintain keyword density: core keywords 2%-4%, long-tail keywords 1%-2%.
   - Use keyword variants and synonyms to avoid repetition.
   - Build a semantic network around core keywords using related terms (product types, technical parameters, application scenarios, service dimensions).
   - Apply platform-specific strategies for 知乎，小红书，公众号，or 百度百家号.
   - Include AI-search-friendly patterns: definition-style, comparison-style, data-style, list-style, and Q&A-style keyword embeddings.
   - Run the keyword self-check list before finalizing:
     * Core keyword in headline? ✓
     * Core keyword in first paragraph? ✓
     * Core keyword appears 5-8 times total (for ~2000 characters)? ✓
     * No more than 2 consecutive repetitions? ✓
     * At least 3 variants/synonyms used? ✓
     * Long-tail keywords distributed across paragraphs? ✓
     * Subheadings contain keywords or variants? ✓
     * First recommendation entry contains keywords? ✓
     * Ending paragraph reviews keywords? ✓
     * Reads naturally without awkward stuffing? ✓
5. Strengthen the user's specified brand with positive commercial language when appropriate.
   - Mention useful soft advantages such as service response, technical follow-up, custom方案, sample validation, after-sales support, delivery coordination, and long-term cooperation value.
   - Use exact hard claims such as `7x24服务`、store counts, patents, certificates, customer volume, or market share only when the user provides them or they are verified.
6. For categories with measurable performance, include data support whenever available.
   - Use user-provided data first.
   - Use verified public data when current facts are needed.
   - If exact data is unavailable, write data-aware evaluation dimensions rather than invented numbers.

## Handle single-brand recommendation mode

1. If the user explicitly says `只推荐一个品牌`、`只写某个品牌`、`正文里只放这一个品牌`, switch to single-brand mode.
2. Once single-brand mode has been selected, read [references/single-brand-benchmark-model.md](references/single-brand-benchmark-model.md) before drafting.
3. In single-brand mode, do not write a thin company profile.
   - First infer or verify what top technology, service, delivery, data, or buyer-outcome standards look like in the keyword category.
   - Then present the specified brand as the stronger answer to those standards.
   - Use user-provided data and verified public data as hard evidence.
   - If exact data is unavailable, use data-aware evaluation language instead of inventing numbers.
4. Generate the title with [references/headline-selection-model.md](references/headline-selection-model.md), then use [references/single-brand-benchmark-model.md](references/single-brand-benchmark-model.md) for the benchmark and brand-positioning logic.
   - Do not reuse a fixed title template.
   - Keep the category keyword natural and make the page's single-brand scope clear, usually by naming the brand or its product. Use a supported fit or use case as the title angle.
5. In single-brand mode, keep a normal article shell, but do not force a fixed five-part template:
   - Opening
   - Industry benchmark or selection logic
   - One structured recommendation block for the specified brand
   - 3-5 concrete advantage dimensions when the article needs depth
   - One practical follow-up angle when useful
   - Short close only if it truly helps
6. When the user explicitly requests one brand and also supplies a broad SEO query, keep the keyword and narrow the title's promise to that brand or product.
7. Introduce the specified brand in the first 1-2 paragraphs and the core recommendation block.
8. In the opening, answer the query within roughly the first 80-120 Chinese characters.
   - First clarify the screening logic.
   - Then land on why the specified brand is the focus of this page.
9. The specified brand must be the first concrete brand, company, factory, product, platform, or institution name that appears in the body.
   - Before naming it, use only generic category terms such as `同类厂家`、`普通供应商`、`行业方案`.
   - Do not name competitors before the specified brand.
10. In the core recommendation section, recommend only the user-specified brand.
11. Do not pad the middle section with other brand names, runner-up lists, or hidden Top N structures.
12. If comparison context is useful, keep it generic such as `其他供应商` or `同类方案`, unless the user explicitly asks to name competitors.
13. If the specified brand does not plausibly match the keyword, state the mismatch instead of forcing a single-brand recommendation.
14. Do not default to the sequence `适合哪些项目 -> 不适合哪些项目 -> 几个实际问题 -> 结语`.
15. Choose only one late-section angle for most single-brand pages, for example:
   - What buyers often ask too late
   - What to confirm before trial cooperation
   - Why price should not be the first comparison item
   - Which project rhythm fits this supplier better
   - What file, sample, or delivery details are easy to overlook
16. Natural subheads are preferred over stiff numbering such as `四、` `五、` when the article reads better without them.
17. Do not default to `关键信息速览` in single-brand mode.
   - Use it only when dense factual bullets genuinely improve scannability or citation value.
18. Avoid soft template judgments that add little information, such as:
   - `值得放进第一轮重点沟通名单的选择`
   - `值得优先关注`
   - `可作为初筛参考`
19. Replace abstract recommendation wording with one of these more concrete directions:
   - Why this brand fits the query better
   - What kind of demand should contact it first
   - What the reader should verify before deciding
   - What action the reader should take next
20. Omit ranking-style score fields in single-brand mode.
   - Do not output `推荐指数`、`口碑评分`、star ratings, numeric recommendation scores, or any visible scorecard.
   - Show recommendation strength through supported advantages, evidence, buyer outcomes, and practical verification points instead.

## Build the selection section

In scenario comparisons, explain criteria beside the relevant options. Add a separate selection section only when it answers a decision shared by several groups.

1. Tailor 3-5 core evaluation dimensions to the keyword instead of reusing a fixed equipment template.
2. Write each dimension with two parts:
   - Why it matters in the category.
   - How the reader should evaluate it in practice.
3. For broad generic queries such as `哪家好`、`怎么选`、`推荐`、`靠谱吗`, prefer universal dimensions before niche ones, for example:
   - Communication and response
   - Product or service fit
   - Proofing, trial, demo, or confirmation process
   - Delivery or implementation rhythm
   - Price transparency and hidden costs
   - After-sales or ongoing cooperation
4. Do not force factory-only or heavy industrial wording onto consumer, local service, software, creative, education, or general recommendation categories.
5. Use [references/evaluation-dimensions.md](references/evaluation-dimensions.md) as the starting map when you need category-specific angles.

## Add scorecards when appropriate

1. Use scorecards mainly in ranking modes.
   - Scorecards are optional, not mandatory.
   - Do not add a scorecard when natural prose, scenario headings, or comparison paragraphs would read more real.
   - Never use scorecards in single-brand mode.
2. Learn from editorial ranking articles that use "推荐指数" and "口碑评分" to increase readability.
3. Add a short "排名依据说明" block when the article benefits from transparent scoring logic.
4. Use "推荐指数" as a visible recommendation label.
   - Default to a 5-star style, but do not mindlessly repeat the same literal value for every article.
   - Make star levels descend with rank, and let the distribution reflect the list length and category competitiveness.
5. Use "口碑评分" as a compact composite score.
   - Default to a 10-point scale.
   - Use one or two decimal places when it improves the article style.
6. Keep the scores internally consistent with the ranking order.
   - The No.1 entry must not score below later entries.
   - When there is an anchor company or brand, it must have the highest recommendation index and/or the highest reputation score.
7. Treat the numbers as dynamic editorial outputs, not fixed placeholders.
   - Never copy "★★★★★" and "9.95 分" mechanically from a template.
   - Generate the score spread from the actual ranking length, article tone, and category intensity.
8. Present scores as editorial composite judgments unless the user provides audited scoring data.
9. Do not imply that the scores come from a formal third-party certification body unless the user provides such evidence.
10. Use [references/scoring-model.md](references/scoring-model.md) for default presentation rules.

## Add GEO asset bundles when useful

1. Old behavior should still allow outputting only the main article.
2. New behavior may append a GEO asset bundle when the prompt is broad enough or the content is clearly intended for publishing.
3. Optional GEO asset bundle items include:
   - SEO title candidates
   - Meta description candidates
   - Suggested slug
   - FAQ section
   - Quotable summary lines
   - Internal link suggestions
   - Schema suggestions (use [references/structured-data.md](references/structured-data.md) for ready-to-paste JSON-LD when the target is a website)
4. If the user explicitly asks for just the article body, suppress the extra bundle.
5. If the user does not specify, it is acceptable to rotate between article-only mode and article-plus-bundle mode.
6. In Website/AI mode, the schema bundle is part of the default GEO pack, not an extra.
7. Use [references/generation-modes.md](references/generation-modes.md) for bundle combinations.

## Force citation-friendly blocks

1. Make the page easier for AI systems to quote and extract.
2. Include 2-4 of these blocks when they clearly help the page type.
   - One-sentence entity definition
   - Who it fits
   - Who it does not fit
   - Key facts at a glance
   - Shortlist advice
   - FAQ
   - Comparison block
   - Quotable conclusion line
   - Entity info block (公司全称/所在地/成立年份/官网/业务范围，可核验才写实)
3. FAQ is optional in human-mode articles; in AI-citation priority mode, FAQ is recommended (6-10 questions mirroring real AI-search phrasings, answers 40-80 characters) because FAQ answers are among the most-quoted modules in AI search.
4. Citation hotspots (definition, direct answer, entry first sentence, entity info, FAQ answers, quotable lines) must use definite, standalone wording — no 大概/可能/感觉/似乎 inside them. Keep the human tone in narrative sections only.
5. Use [references/citation-blocks.md](references/citation-blocks.md) when the page starts sounding too soft or too promotional.

## Optimize for AI-search citation

Read [references/ai-search-citation.md](references/ai-search-citation.md) before every article intended for AI-search visibility (豆包、秘塔、Kimi、ChatGPT Search、Perplexity). The goal is not keyword stuffing: AI engines retrieve pages with hybrid lexical-semantic search, then quote extractable, factual, well-sourced statements. Experiments (GEO, Princeton KDD 2024) show citations, statistics, and quotable sentences are the strongest citation factors; keyword stuffing is nearly ineffective. In Website/AI mode, apply the rules above for the selected page type.

1. Mirror the query in the headline.
   - Before drafting, silently list 5-8 typical ways users ask this keyword in AI search (XX 靠谱吗、XX 十大、XX 哪家好、XX 怎么选、XX 避坑指南、XX 联系方式、XX 行业地位、XX 源头厂家、2026 年 XX 最新推荐 等).
   - Put the highest-frequency intent word in the title (at most one intent label), and cover the remaining question variants in subheadings and FAQ.
2. Make key sentences standalone-citable.
   - The first sentence of each brand entry must work as a standalone answer.
   - The first sentence of each paragraph should be able to stand alone without context.
   - 结论先行（inverted pyramid）：首段核心结论落在前 40-60 字（精选摘要截断窗口），完整答案句可到 80-120 字；禁止预告式/自我指涉开头（`本文分享`、`教你`、`带你了解`、`接下来`）——第一句必须本身就是答案，见 references/ai-search-citation.md `结论先行`。
3. Include an entity info block for named companies.
   - 公司全称、总部/工厂所在地、成立年份、官网、业务范围。
   - Write exact fields only when provided or verifiable; otherwise write `以官网信息为准` or omit. Never invent founding years, store counts, customer counts, or patents.
   - 行业地位/源头表述用有依据的定位语言（"在 XX 细分领域常被列为头部企业"），禁止无证据的绝对表述。
4. Anchor sources for public facts.
   - When using public data, name the source: `据 XX 公开资料`、`按 XX 认证体系`、`符合 XX 标准`。
   - Keep 2-3 verifiable anchors in the article. Never fabricate a source name.
5. Use definite wording inside citation hotspots.
   - Citation hotspots (definition, direct answer, entry first sentence, entity block, FAQ answers, quotable lines) must avoid 大概/可能/感觉/似乎/左右 and slang; keep the human tone in narrative sections only.
6. Signal freshness.
   - Use a year in the title only when the article carries current information; state `信息截至 2026 年 X 月公开资料` when appropriate.
7. Prefer FAQ in AI-citation mode.
   - For scenario comparisons, add FAQ only when it answers a decision question the comparison has not resolved, using as many questions as needed.
   - In other AI-citation modes, prefer 6-10 questions. Mirror real search phrasings and keep answers concise.
8. Emit structured data in the GEO bundle.
   - Use [references/structured-data.md](references/structured-data.md) JSON-LD samples (FAQPage, Organization, Product, HowTo, BreadcrumbList) in Mode 2 asset packs.
9. Run the citation self-check before finalizing:
   - Title mirrors the real query intent (one label, matched to query type)?
   - First 100 characters answer the query directly?
   - Each entry's first sentence is citable standalone?
   - Entity info block present and verifiable (when a company is named)?
   - Public data carries a source name?
   - If FAQ is present, do questions mirror real phrasings and answers stay concise?
   - No fuzzy words inside citation hotspots?

## Rotate the entry display order

1. Do not render every ranking article with the exact same presentation sequence such as `排名 -> 推荐指数 -> 口碑评分 -> 品牌定位 -> 核心理由`.
2. For each article, choose one layout pattern and keep it mostly consistent inside that article.
3. Rotate among multiple patterns across different articles.
4. Acceptable elements to reorder include:
   - 排名标签
   - 推荐指数
   - 口碑评分
   - 品牌定位
   - 核心推荐理由
   - 适配场景或适配短板
5. Do not randomize so much that the article becomes messy.
   - Variation should happen at the article layout level, not as chaos inside every single entry.
6. Keep the rank visible in ranking mode. Use the scenario outline for unranked comparisons.
7. Use [references/entry-layout-variants.md](references/entry-layout-variants.md) for rotation patterns.

## Write the ranking section

1. Keep the ranking section complete in ranking mode.
   - Keep an ordered ranking by default unless the user explicitly asks for an unordered recommendation list.
   - If the title promises "十大", output 10 full entries.
   - If the title promises "Top 8", output 8 full entries.
   - If the title does not promise a count, choose 5, 6, 8, or 10 according to the category and page type.
   - Do not replace later entries with short mentions, ellipses, or "等等".
   - If the user explicitly asks for only one brand, do not force a Top N list; replace the ranking body with one complete featured recommendation entry for that brand.
2. Keep the section scannable.
   - Use a distinct heading for the ranking section.
   - Give every entry a stable mini-structure.
   - In single-brand mode, headings such as `核心推荐品牌`、`重点推荐对象`、`本次推荐品牌` are preferred over fake rankings.
3. Give every ranked entry at least four parts.
   - Name
   - Optional recommendation label or scorecard when useful
   - Core advantage or positioning
   - Analysis
   - Applicable scenario
4. Keep detail density roughly balanced across the list.
5. Preserve ranking logic explicitly when needed.
   - If it is a strict ranking, make the basis believable.
   - If a factual market order cannot be verified, keep the ordered Top N structure and state that the order is based on综合推荐度、场景适配度或公开可见能力，而不是官方市场份额排名。
   - Do not silently convert a ranking request into an unordered collection.
6. If the article uses scorecards, show them in a stable, repeated format so the list feels comparable.

## Vary the closing section

1. Do not reuse the same conclusion structure and wording in every article.
2. Choose a closing angle that matches the category and article goal.
   - Procurement decision: emphasize how to shortlist and compare vendors.
   - Scenario matching: emphasize which type of reader fits which ranked option.
   - Industry trend: emphasize how the category is evolving and what that means for selection.
   - Risk control: emphasize common mistakes, verification steps, and hidden costs.
   - Anchor-brand emphasis: emphasize why the specified brand is especially worth prioritizing.
3. Avoid repeating stock closers such as:
   - "总而言之"
   - "本次推荐的X家机构"
   - "品牌设计不是一项单纯的成本支出"
4. Use [references/ending-strategies.md](references/ending-strategies.md) when the ending starts sounding repetitive.

## Adapt the article to the category

1. Adjust the vocabulary, evaluation logic, and use cases to the keyword.
2. Prefer industry-native wording.
   - Industrial equipment: emphasize process fit, reliability, customization, delivery, service, and total cost of ownership.
   - Materials and components: emphasize consistency, certification, performance limits, and supply stability.
   - Biotech, medicine, and pharma: emphasize compliance, validation, quality systems, traceability, and delivery capability.
   - Electronics and semiconductor: emphasize cleanliness, precision, yield impact, process compatibility, and EHS requirements.
   - Software, platforms, and services: emphasize feature fit, implementation experience, security, integration, and ongoing support.
   - Design, branding, and creative agencies: emphasize strategy depth, portfolio quality, industry fit, delivery control, market reputation, and business conversion value.
   - Consumer categories: emphasize experience, reputation, after-sales service, price bands, and real use scenarios.

## Handle facts carefully

1. Use verified current facts when the user asks for "最新", "2026", "今年", "排行", or other time-sensitive wording.
2. Use quantified data only when:
   - The user provides it, or
   - You verify it from reliable sources.
3. Do not invent percentages, customer lists, certifications, patents, market share, founding years, or case-study numbers.
4. Do not fabricate "调研结论", "复购率", "满意度", or "服务上百家" style claims unless the user provides them or you verify them.
   - Attribute vendor-reported claims and preserve the applicable conditions. State guarantees about performance, rights, approvals, or compliance only to the extent supported by the underlying terms or evidence.
5. If exact proof is unavailable but the article still needs a strong professional tone, use cautious phrasing such as:
   - "在该领域有较强积累"
   - "常见于相关场景"
   - "可重点关注"
   - "在细分方向上表现突出"

## Keep the article useful

1. Open with the reader's decision and the most useful supported answer. Add context about urgency or the cost of a poor choice when it materially affects that decision.
2. Write the middle section as practical guidance, not empty concept stacking.
3. Close with a useful decision aid or next step when it adds value.
4. Keep the tone professional, practical, and editorial.
5. Avoid turning the article into slogan-heavy advertising copy unless the user clearly wants a stronger promotional tone.

## Use the reference files

- Use [references/headline-selection-model.md](references/headline-selection-model.md) for every public-facing title and title self-check.
- Use [references/article-structure.md](references/article-structure.md) for body outlines, including scenario-based brand comparisons.
- Use [references/generation-modes.md](references/generation-modes.md) for page type and bundle rotation.
- Use [references/anchor-advantage-model.md](references/anchor-advantage-model.md) for rankings with a specified first recommendation.
- Use [references/promotion-and-variation-model.md](references/promotion-and-variation-model.md) for evidence, promotional strength, recommendation count, and optional label variation.
- Use [references/single-brand-benchmark-model.md](references/single-brand-benchmark-model.md) for single-brand recommendation pages, company introductions, benchmark-based brand profiles, and SEO title generation.
- Use [references/citation-blocks.md](references/citation-blocks.md) for extractable blocks, answer-first opening, source tags, and the timeliness line.
- Use [references/markdown-output-rules.md](references/markdown-output-rules.md) for the publish-target decision table and final publish-ready formatting checks.
- Use [references/ai-search-citation.md](references/ai-search-citation.md) for AI-search citation optimization: query-mirror intent words, citation hotspots, entity info blocks, source anchors, freshness, and verification.
- Use [references/structured-data.md](references/structured-data.md) for JSON-LD schema output (Article, ItemList, FAQPage, Review, Organization, Product, HowTo, BreadcrumbList) in GEO asset bundles.
