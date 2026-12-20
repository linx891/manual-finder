---
name: manual-finder
description: Find official manuals and model-specific troubleshooting evidence across product categories for repair apps. Use for manual lookup, error codes, owner-safe checks, and sourced rule records. Match exact model, market and revision; do not diagnose from a code alone.
license: MIT
compatibility: Requires public web search and document reading; local PDF/OCR is optional. No inference API is required in downstream apps using exported rule records.
metadata:
  version: "0.1.0"
---
# Manual Finder

Turn a brand, exact model, and optional fault into traceable evidence a repair app can use. This is an Agent Skill, not a database or a guaranteed diagnosis service.

## 1. Establish product identity

- Capture brand, full model and market. Add revision, model year, type code or serial **range** only where they change applicability. Ask for a cropped model-label photo if necessary; do not collect a full serial number, VIN, address or private purchase record. Never send a photo to a search engine.
- Preserve suffixes, leading zeroes, and the original error code. Normalize only casing, width and spacing where safe. An alias or shared family is valid only if the official source lists the exact model or an explicit coverage rule that includes it.
- If identity is missing, return `identity_required`. If compatible markets or versions conflict and applicability cannot be established, return `ambiguous`. Never assign a meaning based only on a code.

## 2. Search broadly; verify narrowly

Default output language: English. Search across regions and local languages; report original document language and the applicable market separately. Spell out when an English paraphrase comes from a non-English source. A public preview can establish identity or coverage, not unseen procedures.

- Search manufacturer product support, downloads, owner/user manuals, troubleshooting tables, official FAQs, maintenance manuals, parts diagrams, and public service bulletins. Also check authorised regional distributors and regulators when relevant. Search in the product's market language and English. Example queries: `"<full model>" ("user manual" OR "使用说明书" OR "取扱説明書")`; `site:<manufacturer-domain> "<full model>" "<code>"`.
- Sweep across document types and regions, including long-tail products (agriculture, marine, sewing, instruments, pumps, HVAC, assistive equipment, and workshop machinery); do not fill gaps with a similar model. Group distinct market, revision and document types instead of collapsing them. Deduplicate equal URLs and verified copies. Record the public inventory and links even when some documents yield no usable rule. Keep links and minimal paraphrases, not mirrored PDFs; do not bypass access restrictions or automate against site terms.
- Check manufacturer ownership or an official link to the document host. Open the original. Confirm the exact model/coverage, region, document revision (or null if unstated), and the precise heading/table row/page. For scanned PDFs, use local OCR if available, then visually verify ambiguous letters/numbers in the original. An unreadable page or a search snippet is not evidence.
- An OEM-authorized mirror is secondary. Treat unofficial mirrors, community posts, and third-party catalogues as discovery clues only. If no applicable official content is verified after a bounded search, return `not_found` with query/locale notes; this is not proof the manual does not exist.

## 3. Output a record suitable for an app

Use [record contract](record-contract.md). Distinguish the manufacturer's description from a suspected cause and from an actually confirmed diagnosis. Never infer the failed part from the code alone. Keep documents indexed even if they have no safety-approved rule. Export only verified, exact-scope rules; an absent code returns unknown. A rule carries source URL, page or heading, coverage, and the verification date.

- If the manufacturer explicitly permits an ordinary user action, paraphrase it and preserve conditions, warnings and stop conditions. Otherwise mark `service_only`. Do not turn technician-only procedures into end-user instructions.
- Do not provide operating, repair or disassembly steps for prohibited weapons or offensive systems. For high-risk products or symptoms (high voltage, gas, pressure, fire, refrigerant, lithium damage, vehicle safety systems, industrial machinery, critical medical equipment), restrict output to verified identity/source and safe escalation. Do not defeat interlocks or ask a user to recreate a dangerous fault.
- Keep public documentation distinct from pricing and purchase advice. Do not invent costs, solicit private data, or contact a vendor.

## 4. Export verified rules, not a runtime AI dependency

A developer can review and bundle the small JSON records during build time, then look up exact brand + model + market/revision + code locally at runtime. Search and parsing may use an agent during authoring; the offline lookup itself uses no AI API. If a rule cannot be matched exactly or sources are in conflict, do not silently fall back to another product.

See [evaluation fixtures](cases.json) for cross-category examples and negative controls.
