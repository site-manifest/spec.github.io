---
layout: default
title: AI Web Standard v1.0 — ai.txt & AI Page Metadata
description: An open community specification for site-level context (ai.txt) and page-level AI rules, verified facts, and question-answer metadata.
---

# AI Web Standard v1.0
**An Open Specification for Site-Level Context (`/ai.txt`) & Page-Level AI Metadata**

* **Status:** Open Community Proposal (v1.0)
* **Inventors:** Atul Jindal, Bryant Burciaga
* **Last Updated:** 2026-12-07

---

## Overview

Modern AI agents, answer engines, and web readers spend unnecessary tokens and bandwidth guessing what a website offers, whether facts are current, and how page content may be used.

The **AI Web Standard (v1.0)** solves this with a clean, two-layer design:

1. **Site Level (`/ai.txt`):** A plain-text root file describing what the business or site is about, its products/services, location, and key buyer/user questions.
2. **Page Level (`<meta>` + Page JSON):** Lightweight HTML `<meta>` tags and structured JSON defining page version, last update date, AI usage permissions (answers vs. model training), verified facts, and questions answered by that specific page.

---

## Layer 1: `/ai.txt` (Site-Level Overview)

Host `/ai.txt` at the root of your domain (e.g., `https://example.com/ai.txt`) served with `Content-Type: text/plain; charset=utf-8` or `text/markdown`.

### Required Headers
* `Standard: ai-txt/1.0` — Declares the specification version.
* `Site:` — Canonical root URL of the website.
* `Updated:` — ISO date (`YYYY-MM-DD`) of the last update to `/ai.txt`.

### Core Sections
* **`Business:`** Plain-language summary of what the organization or website does.
* **`Products:`** Bullet list of core products, services, or offerings.
* **`Location:`** Physical service area, headquarters, or `Global` / `Online`.
* **`Key Questions:`** High-level questions users ask, mapped directly to the URL (`->`) that answers each question.

### Example `/ai.txt`

```text
Standard: ai-txt/1.0
Site: https://example.com
Updated: 2026-12-07

Business:
We help small teams track customer feedback and find what drives growth.

Products:
- Shared Intelligence Workspace: Collects posts, ads, and docs into clean insights.

Location:
San Francisco Bay Area, CA (Available online worldwide)

Key Questions:
- Q: Who is this built for? -> https://example.com/about
- Q: How does pricing work? -> https://example.com/pricing
- Q: Who is this NOT a good fit for? -> https://example.com/faq#not-a-fit
```

---

## Layer 2: Page `<meta>` Tags & Page JSON

While `/ai.txt` covers the whole site, individual pages change at different speeds and may have different usage rules. Add the following `<meta>` tags inside the `<head>` of any HTML page.

### Required & Recommended `<meta>` Tags

| Meta Tag `name` | Example `content` | Description |
| :--- | :--- | :--- |
| `ai-page-version` | `1.0` | Version of the page metadata format. |
| `ai-page-updated` | `2026-12-07` | ISO date (`YYYY-MM-DD`) when the page content or facts last changed. |
| `ai-answers` | `allow` \| `disallow` | Whether AI answer engines and assistants may quote or summarize this page. |
| `ai-training` | `allow` \| `disallow` | Whether this page's content may be used for AI model training. |
| `ai-facts-ref` | `#ai-page-data` | DOM ID selector (`#id`) or URL pointing to the page's structured JSON block. |

### Structured Page JSON Schema (`#ai-page-data`)

Keep `<meta>` tags lightweight by placing structured facts and question-answer pairs inside a `<script type="application/json">` block (or external JSON file referenced by `ai-facts-ref`).

* **`version`** *(string)*: Schema version (`"1.0"`).
* **`updated`** *(string)*: ISO date (`"YYYY-MM-DD"`) matching `ai-page-updated`.
* **`facts`** *(array)*: Verified, atomic claims supported by the page:
  * `fact` *(string)*: Clear, factual statement.
  * `verified` *(string)*: Date (`"YYYY-MM-DD"`) the fact was last verified.
* **`questions`** *(array)*: Specific questions answered on this page:
  * `question` *(string)*: Natural user or buyer question.
  * `answer` *(string)*: Direct, concise answer grounded in the page text.

### Example HTML Implementation

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Pricing — Acme Tools</title>

  <!-- AI Web Standard v1.0 -->
  <meta name="ai-page-version" content="1.0">
  <meta name="ai-page-updated" content="2026-12-07">
  <meta name="ai-answers" content="allow">
  <meta name="ai-training" content="disallow">
  <meta name="ai-facts-ref" content="#ai-page-data">
</head>
<body>
  <h1>Simple, Transparent Pricing</h1>
  <p>Our Starter plan is $29/month and includes up to 3 team seats. Cancel anytime.</p>

  <script id="ai-page-data" type="application/json">
  {
    "version": "1.0",
    "updated": "2026-12-07",
    "facts": [
      {
        "fact": "Starter plan is $29/month and includes up to 3 seats.",
        "verified": "2026-12-07"
      }
    ],
    "questions": [
      {
        "question": "Can I cancel anytime?",
        "answer": "Yes, you can cancel or switch plans anytime from your account settings."
      }
    ]
  }
  </script>
</body>
</html>
```

---

## Implementation Guidelines

1. **Ground Every Fact in Visible Content:** Every item in `facts` and `questions` must accurately reflect visible text on the page. Do not include hidden claims or keyword stuffing.
2. **Keep Metadata Concise:** Include only high-signal facts and real user questions—do not duplicate full article text inside the JSON block.
3. **Update Dates on Change:** Update `ai-page-updated` and `updated` whenever pricing, product limits, or factual answers change.
4. **Respect Server Crawling Rules:** This standard complements `robots.txt` (crawler access) and HTTP caching headers (`ETag`, `304 Not Modified`); it does not replace server-level access controls.

---

## Attribution & License

* **Co-Inventors:** Atul Jindal and Bryant Burciaga
* **License:** Open for public adoption, implementation, and community feedback under CC BY 4.0 / MIT.
