---
name: literature-search-keyword
description: Generate literature search keywords for academic research. Use this skill when you need to create search queries for CNKI (知网) or Web of Science, particularly for generating keyword combinations for academic literature review. The user wants to search academic journals in specific fields (economics, management, accounting/finance) at specific tiers (A, B, C level). They need help with: (1) generating comprehensive keyword lists around a research topic, (2) combining keywords in proper search syntax (SU for subject, KY for keywords, TKA for topic/abstract), (3) selecting appropriate journals from their institution's approved list. This skill is for academic researchers, PhD students, and faculty doing literature reviews.
---

# Literature Search Keyword Generator

This skill helps you generate search queries for academic literature databases. Given a research topic and desired journal sets, it outputs ready-to-use search strings for CNKI (知网) and Web of Science.

## Output Formats

### CNKI (知网) Professional Search

Use the format:
```
SU=('关键词1'+'关键词2') AND SU=('企业'+'公司') AND LY=('期刊1'+'期刊2')
```

Where:
- `SU=` = subject/title search
- `KY=` = keyword search (optional, add as additional AND clause)
- `TKA=` = topic/abstract search (optional)
- `LY=` = journal name filter

Combine terms with `+` (OR logic) and clauses with `AND`.

**Example for intangible assets, management B+ journals:**
```
SU=('无形资产'+'无形资本'+'知识资产'+'智力资本'+'知识产权'+'无形资源'+'专利'+'商标'+'版权'+'著作权'+'非专利技术'+'专有技术'+'研发投入'+'R&D'+'人力资本'+'组织资本'+'品牌资产'+'商誉'+'创新资本'+'关系资本'+'结构资本'+'品牌价值') AND SU=('企业'+'公司'+'厂商'+'组织'+'机构'+'上市公司') AND LY=('管理世界'+'管理科学学报'+'会计研究'+'南开管理评论'+'中国软科学'+'公共管理学报'+'科学学研究'+'科研管理'+'外国经济与管理'+'中国行政管理'+'审计研究')
```

### Web of Science

Use the format:
```
TS=( "keyword1" OR "keyword2" ) AND TS=( firm* OR business* ) AND SO=( "Journal Name" OR "Journal Name" )
```

Where:
- `TS=` = topic search (title/abstract/keywords)
- `SO=` = source journal filter

**Example:**
```
TS=( "intangible capital" OR "intangible assets" OR "intellectual capital" OR "knowledge assets" ) AND TS=( firm* OR business* OR compan* OR corporat* ) AND SO=( "Academy Of Management Journal" OR "Academy Of Management Review" OR "Administrative Science Quarterly" OR "Strategic Management Journal" )
```

## How to Generate Keywords

When the user provides a research topic:

1. **Identify the core concept** - extract the main research theme
2. **Generate keyword variations** - include synonyms, related terms, English/Chinese equivalents, common abbreviations
3. **Add entity keywords** - include terms for "enterprise", "company", "firm" etc.
4. **Select journal sets** - match the user's requested field and tier to the appropriate journal list

## Keyword Generation Strategy

For a research topic, generate keywords covering:
- Core terms (primary concept names)
- Synonyms (alternative names for the same concept)
- Related concepts (adjacent terms that appear in relevant literature)
- Narrower terms (specific aspects or subcategories)
- Broader terms (general category names)
- Common abbreviations
- Alternative translations (for Chinese-to-English work)
- Common collocations (frequently paired terms)

## Journal Lists Reference

The journal lists are stored in `references/journals.md`. Read that file to get the exact journal names for each category.

**CNKI Journal Tiers:**
- 经济学B+ (Economics B+): highest tier economics journals
- 管理学B+ (Management B+): highest tier management journals
- 经济学C (Economics C): second tier economics journals
- 管理学C (Management C): second tier management journals

**WoS Journal Tiers:**
- 管理A (Management A): top management journals
- 会计/金融A (Accounting/Finance A): top accounting/finance journals
- 经济A (Economics A): top economics journals
- 管理B (Management B): second tier management journals
- 会计/金融B (Accounting/Finance B): second tier accounting/finance journals
- 经济B (Economics B): second tier economics journals
- 管理C (Management C): third tier management journals
- 会计/金融C (Accounting/Finance C): third tier accounting/finance journals

## Workflow

When user asks to generate keywords for a topic:

1. Ask for clarification: research topic + desired journal tier + database (CNKI or WoS or both)
2. Read the journal list from `references/journals.md`
3. Generate comprehensive keywords covering the topic
4. Format the output in the appropriate syntax
5. Provide both Chinese (for CNKI) and English (for WoS) versions if both databases are requested

## Output Presentation

Always present the final search string in a code block so the user can copy it directly. Also explain what each part does.

For Chinese output: use the CNKI format with Chinese journal names from the reference file.
For English output: use the WoS format with exact journal names from the reference file.

When the user provides a topic like "无形资产" (intangible assets), generate keywords including but not limited to: '无形资产', '无形资本', '知识资产', '智力资本', '知识产权', '无形资源', '专利', '商标', '版权', '著作权', '非专利技术', '专有技术', '研发投入', 'R&D', '人力资本', '组织资本', '品牌资产', '商誉', '创新资本', '关系资本', '结构资本', '品牌价值'

Include entity terms like: '企业', '公司', '厂商', '组织', '机构', '上市公司' (for CNKI) or firm*, business*, compan*, corporat* (for WoS)