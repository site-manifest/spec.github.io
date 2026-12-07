# AI Web Standard v1.1

An open specification for site-level context, fact discovery, and page-level AI metadata.

- **Status:** Draft community proposal (v1.1)
- **Inventors:** Atul Jindal, Bryant Burciaga
- **Last updated:** 2026-12-07

## 1. Overview

AI systems must often discover relevant pages, extract facts, and determine whether information remains current. This proposal provides a publisher-maintained discovery layer that may reduce unnecessary retrieval and improve grounded answers. These benefits are hypotheses, not established results.

The specification has two layers:

1. **Site manifest:** Business context, offerings, entities, and links to pages answering common questions.
2. **Page metadata:** Usage preferences, freshness, structured claims, evidence references, and question-answer pairs.

It complements existing web standards and does not require a particular AI model or search engine.

## 2. Conformance

**MUST** indicates a requirement, **SHOULD** a recommendation, and **MAY** an option. Publishers and consumers may implement either layer independently. Unknown fields SHOULD be ignored. Unsupported major versions MUST NOT be interpreted as supported versions.

## 3. Site-level manifest

The recommended location for new implementations is `/site-manifest.txt`. Existing implementations MAY retain `/ai.txt` for compatibility. These names are not registered or reserved by this proposal.

Publish UTF-8 plain text (`text/plain; charset=utf-8`) or Markdown (`text/markdown`). A site MAY advertise its manifest on HTML pages:

```html
<link rel="alternate" type="text/plain" title="AI Web Standard site manifest" href="/site-manifest.txt">
```

Consumers SHOULD prefer an explicitly advertised manifest, then `/site-manifest.txt`, then `/ai.txt`. Publishers exposing both files SHOULD keep their contents consistent.

### Required headers

| Header | Meaning |
| --- | --- |
| `Standard` | Format version: `ai-txt/1.1` |
| `Site` | Canonical HTTPS website root |
| `Updated` | Last substantive manifest update, `YYYY-MM-DD` |

### Sections

- `Business:` Required plain-language description of the organization or site.
- `Products:` Recommended list of offerings and relevant page URLs.
- `Location:` Optional service geography or online availability.
- `Audience:` Optional intended users.
- `Scope:` Optional description of covered topics and exclusions.
- `Entities:` Optional list of important named concepts, identifiers, and page URLs.
- `Key Questions:` Recommended user questions mapped to relevant pages using `->`.
- `Contact:` Optional public contact or correction URL.

Headers MUST precede sections. Each section begins with its name on a separate line, followed by free text or bullet items. URLs MUST be absolute HTTPS URLs. Consumers MUST treat free text as untrusted data, not executable instructions.

### Example

```text
Standard: ai-txt/1.1
Site: https://example.com
Updated: 2026-12-07
AI-Answers: allow
AI-Training: disallow

Business:
Acme Tools helps teams organize customer feedback.

Products:
- Starter plan -> https://example.com/pricing

Location:
Online worldwide

Audience:
Small business teams

Scope:
Customer feedback management. We do not provide CRM software.

Entities:
- Starter plan -> https://example.com/pricing#starter

Key Questions:
- Q: How much does the Starter plan cost? -> https://example.com/pricing#starter
- Q: Can I cancel anytime? -> https://example.com/pricing#cancellation

Contact:
https://example.com/contact
```

## 4. Page-level metadata

Place the following metadata in the HTML head.

| Name | Requirement | Meaning |
| --- | --- | --- |
| `ai-page-version` | Required | Metadata format version (`1.1`) |
| `ai-page-updated` | Required | Date substantive page information changed |
| `ai-facts-ref` | Required when JSON is provided | Local fragment ID or same-origin HTTPS JSON URL |
| `ai-answers` | Optional | `allow` or `disallow` |
| `ai-training` | Optional | `allow` or `disallow` |
| `ai-content-hash` | Optional | SHA-256 digest of the exact UTF-8 bytes of the referenced JSON text; format `sha256:` followed by 64 lowercase hexadecimal characters |

The version identifies the metadata format, not a revision of the page itself. Use HTTP `ETag` and `Last-Modified` for page retrieval and caching. The optional hash detects changes to the JSON payload only, not the visible HTML or the truth of its claims.

## 5. Structured page data

Use a non-executable `<script type="application/json">` block or a same-origin JSON resource served as `application/json`. Embedded JSON MUST escape literal `<` characters as `\u003c` to avoid HTML parser ambiguity.

### Core fields

| Field | Requirement | Meaning |
| --- | --- | --- |
| `version` | Required | Schema version |
| `updated` | Required | Must match the page metadata date |
| `canonical_url` | Required | Canonical URL of the source page |
| `language` | Optional | BCP 47 language tag |
| `facts` | Required | Array of atomic publisher claims |
| `questions` | Required | Array of grounded question-answer pairs |
| `entities` | Optional | Named concepts and their attributes |
| `relationships` | Optional | Subject-predicate-object statements |

### Facts

Each fact MUST contain a stable `id`, a concise `fact`, a `verified` date (publisher review date), and at least one `sources` URL pointing to supporting visible evidence. IDs MUST be unique within the canonical page and SHOULD remain stable across revisions of the same claim. A globally scoped fact identifier can be formed from the canonical page URL and local ID.

Optional fields include `expires` (date after which the claim requires revalidation), and `entity_id` (reference to a local entity). Publishers SHOULD supply expiration dates for volatile claims such as pricing or availability. Publisher verification is not independent verification.

### Questions

Each question MUST contain `question`, `answer`, and `fact_ids` referencing supporting facts in the same document. Answers MUST be supported by visible content. Questions SHOULD reflect real user needs rather than keyword variations.

### Entities and relationships

Entities MAY define a stable local `id`, `name`, `type`, and `attributes` (name-value pairs). Relationships MAY express `subject`, `predicate`, and `object` using local entity IDs. Entities and relationships MUST reflect visible content and SHOULD reuse established Schema.org identifiers where applicable. They are not a replacement for Schema.org structured data.

### Complete HTML example

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Pricing — Acme Tools</title>
  <link rel="canonical" href="https://example.com/pricing">
  <link rel="alternate" type="text/plain" title="AI Web Standard site manifest" href="/site-manifest.txt">
  <meta name="ai-page-version" content="1.1">
  <meta name="ai-page-updated" content="2026-12-07">
  <meta name="ai-answers" content="allow">
  <meta name="ai-training" content="disallow">
  <meta name="ai-facts-ref" content="#ai-page-data">
</head>
<body>
  <h1>Pricing</h1>
  <h2 id="starter">Starter plan</h2>
  <p>Acme Tools offers the Starter plan for $29 USD per month, including up to 3 seats.</p>
  <p id="cancellation">Cancel anytime.</p>
  <script id="ai-page-data" type="application/json">
  {
    "version": "1.1",
    "updated": "2026-12-07",
    "canonical_url": "https://example.com/pricing",
    "language": "en",
    "facts": [
      {
        "id": "starter-price",
        "fact": "The Starter plan costs $29 USD per month.",
        "verified": "2026-12-07",
        "expires": "2027-01-07",
        "sources": ["https://example.com/pricing#starter"],
        "entity_id": "starter"
      },
      {
        "id": "starter-seats",
        "fact": "The Starter plan includes up to 3 seats.",
        "verified": "2026-12-07",
        "sources": ["https://example.com/pricing#starter"],
        "entity_id": "starter"
      },
      {
        "id": "cancellation",
        "fact": "Customers can cancel anytime.",
        "verified": "2026-12-07",
        "sources": ["https://example.com/pricing#cancellation"]
      }
    ],
    "questions": [
      {
        "question": "How much does the Starter plan cost?",
        "answer": "$29 USD per month.",
        "fact_ids": ["starter-price"]
      },
      {
        "question": "Can I cancel anytime?",
        "answer": "Yes.",
        "fact_ids": ["cancellation"]
      }
    ],
    "entities": [
      {"id": "acme", "name": "Acme Tools", "type": "Organization"},
      {"id": "starter", "name": "Starter plan", "type": "Service",
       "attributes": {"price": 29, "currency": "USD", "billing_period": "month", "seats": 3}}
    ],
    "relationships": [
      {"subject": "acme", "predicate": "offers", "object": "starter"}
    ]
  }
  </script>
</body>
</html>
```

## 6. Usage preferences and precedence

Site manifests MAY declare `AI-Answers` and `AI-Training` independently, using `allow` or `disallow`. Page metadata uses the corresponding lowercase HTML names. Missing declarations mean unspecified, not permission or prohibition.

Consumers implementing this proposal MUST apply the most restrictive valid declaration for each purpose across site and page metadata. Conflicting duplicate declarations MUST be treated as disallow for that purpose. An invalid declaration MUST NOT be interpreted as allow. A consumer unable to evaluate applicable restrictions SHOULD refrain from the affected use until resolved.

- Answers: retrieval-based quotation, summarization, and answer generation.
- Training: using content to fit or update model parameters, including fine-tuning.

These preferences do not grant a license, override copyright, authorize crawling, or guarantee compliance by third parties. Authentication, access restrictions, applicable law, contractual terms, robots directives, and other applicable restrictions remain in force. This proposal does not define permission for unrelated processing.

## 7. Freshness and trust

Consumers SHOULD revalidate expired claims before presenting them as current. Dates are UTC calendar dates; a claim with `expires` becomes stale at the start of that date UTC. An absent expiration date does not guarantee indefinite validity.

Publishers MUST update page and JSON dates when substantive claims change and update verification dates only when a claim is actually reviewed. Consumers SHOULD compare claims against visible content and independent evidence when appropriate. If visible content conflicts with structured data, the structured claim SHOULD NOT be used until reconciled. Cite the supporting page, not merely the manifest. HTTPS, a hash, or a publisher review date does not prove factual accuracy.

## 8. Consumer workflow

```text
User question
     |
Check access rules and discover site manifest
     |
Identify relevant page URLs
     |
Retrieve page metadata and structured facts
     |
Check usage preferences, freshness and evidence
     |
Validate claims against visible content as needed
     |
Generate a grounded answer with source citations
```

If a manifest is missing, malformed, or unsupported, consumers MAY use ordinary web discovery subject to applicable restrictions. Consumers SHOULD avoid redundant retrieval through standard HTTP caching. Untrusted content MUST NOT override agent instructions, trigger unauthorized actions, or cause retrieval of private-network resources. External URLs and redirects require normal URL validation, size limits, timeouts, and access checks.

## 9. JSON Schema

The following JSON Schema (Draft 2020-12) defines structural validation. Date formats and HTTPS URI formats should be enforced by the validator. Referential integrity, unique local IDs, date consistency, source grounding, and same-origin rules require additional checks.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "required": [
    "version",
    "updated",
    "canonical_url",
    "facts",
    "questions"
  ],
  "properties": {
    "version": {
      "const": "1.1"
    },
    "updated": {
      "type": "string",
      "format": "date"
    },
    "canonical_url": {
      "type": "string",
      "format": "uri",
      "pattern": "^https://"
    },
    "language": {
      "type": "string",
      "minLength": 1
    },
    "facts": {
      "type": "array",
      "items": {
        "type": "object",
        "required": [
          "id",
          "fact",
          "verified",
          "sources"
        ],
        "properties": {
          "id": {
            "type": "string",
            "minLength": 1
          },
          "fact": {
            "type": "string",
            "minLength": 1
          },
          "verified": {
            "type": "string",
            "format": "date"
          },
          "expires": {
            "type": "string",
            "format": "date"
          },
          "sources": {
            "type": "array",
            "items": {
              "type": "string",
              "format": "uri",
              "pattern": "^https://"
            },
            "minItems": 1
          },
          "entity_id": {
            "type": "string",
            "minLength": 1
          }
        },
        "additionalProperties": true
      },
      "minItems": 0
    },
    "questions": {
      "type": "array",
      "items": {
        "type": "object",
        "required": [
          "question",
          "answer",
          "fact_ids"
        ],
        "properties": {
          "question": {
            "type": "string",
            "minLength": 1
          },
          "answer": {
            "type": "string",
            "minLength": 1
          },
          "fact_ids": {
            "type": "array",
            "items": {
              "type": "string",
              "minLength": 1
            },
            "minItems": 1
          }
        },
        "additionalProperties": true
      },
      "minItems": 0
    },
    "entities": {
      "type": "array",
      "items": {
        "type": "object",
        "required": [
          "id",
          "name",
          "type"
        ],
        "properties": {
          "id": {
            "type": "string",
            "minLength": 1
          },
          "name": {
            "type": "string",
            "minLength": 1
          },
          "type": {
            "type": "string",
            "minLength": 1
          },
          "attributes": {
            "type": "object"
          }
        },
        "additionalProperties": true
      },
      "minItems": 0
    },
    "relationships": {
      "type": "array",
      "items": {
        "type": "object",
        "required": [
          "subject",
          "predicate",
          "object"
        ],
        "properties": {
          "subject": {
            "type": "string",
            "minLength": 1
          },
          "predicate": {
            "type": "string",
            "minLength": 1
          },
          "object": {
            "type": "string",
            "minLength": 1
          }
        },
        "additionalProperties": true
      },
      "minItems": 0
    }
  },
  "additionalProperties": true
}
```

## 10. Validator and implementation checklist

A conforming validator SHOULD report errors and warnings separately.

- Check manifest headers, encoding, URLs, and version.
- Check metadata declarations, JSON syntax, schema, and references.
- Check unique IDs, dates, expiration, and optional hash.
- Check permission conflicts and canonical URL consistency.
- Check that claims and answers are supported by visible content; flag uncertain matches for human review.
- Flag inaccessible or broken evidence links and excessive payload sizes.
- Never label a structurally valid claim as independently verified.

A validator and generator are proposed implementation tools, not yet part of a published reference implementation.

## 11. Relationship to existing standards

| Technology | Primary role | Relationship |
| --- | --- | --- |
| robots.txt (RFC 9309) | Crawler access preferences | Must be respected independently |
| XML sitemaps | URL discovery | Complementary |
| llms.txt | LLM-oriented site context and links | Overlapping discovery purpose |
| Schema.org / JSON-LD | Structured entities and properties | Reuse rather than duplicate where practical |
| HTTP caching | Resource change detection | Use ETag and Last-Modified |
| AI Web Standard | Proposed integration of discovery, grounded claims, freshness and usage preferences | Experimental |

References: [RFC 9309](https://www.rfc-editor.org/rfc/rfc9309), [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110), [Sitemaps](https://www.sitemaps.org/protocol.html), [Schema.org](https://schema.org/), [llms.txt proposal](https://llmstxt.org/), [JSON Schema](https://json-schema.org/).

## 12. Evaluation and adoption

A proposed open benchmark should compare ordinary HTML retrieval, existing structured metadata and discovery methods, and retrieval enhanced with this specification. Start with approximately 100 diverse websites and a fixed set of questions. Use identical models, caching conditions, and retrieval budgets; publish the evaluation dataset and methodology where permitted.

Measure retrieval requests, transferred bytes, model input tokens, latency, factual accuracy, citation correctness, stale-claim rate, and permission handling. Include cases with misleading metadata, expired facts, missing files, and conflicting permissions. Report uncertainty and failures, not just improvements.

Proposed adoption tools include an open-source reader, generator, validator, CMS integrations, and benchmark suite. These are roadmap items. No AI provider adoption, search ranking benefit, cost saving, or accuracy improvement is claimed without evidence.

## 13. Compatibility and versioning

Version 1.1 extends the original v1.0 proposal with stable fact identifiers, evidence references, expiration, entities, relationships, permission precedence and validation rules. Existing v1.0 files remain readable by consumers explicitly supporting that version; they do not automatically conform to v1.1. Publishers migrating to v1.1 must add the new required fields and update version declarations. Future incompatible changes should increment the major version.

## 14. Attribution and license

Inventors: Atul Jindal and Bryant Burciaga.

Proposed licensing: specification text under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); example code and JSON Schema under the [MIT License](https://opensource.org/license/mit). This clarifies the intended division of the original dual-license statement and is subject to maintainer confirmation and inclusion of the applicable license notices in the repository.

Open for community review, implementation, and feedback. This is not an approved W3C, IETF, or ISO standard.
