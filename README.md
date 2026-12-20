# Manual Finder

An open Agent Skill for repair-app developers. Find the official document for an exact product, extract traceable troubleshooting evidence, and ship reviewed rules to an offline lookup table.

Worldwide and category-agnostic by design. Search the manufacturer's relevant regional site, including non-English originals; report evidence in English by default. A local variant never inherits rules from a different market without documented coverage.

## Use

1. Install this repository as an Agent Skill wherever your agent supports [Agent Skills](https://agentskills.io/specification), keeping the folder name `manual-finder`.
2. Ask: “Use Manual Finder to verify the meaning of OE for LG WD-12MRS (Taiwan) and produce an evidence record for my repair app.”
3. Review the cited manufacturer source before publishing or bundling any rule. Apps can do the subsequent lookup offline without an inference API.

v0.1 includes sourced references for 11 product categories and negative controls. These are reproducible evaluation fixtures, not a comprehensive catalogue, customer tests, or a claim of autonomous diagnostic accuracy.

Browse the [skill](SKILL.md), [record contract](record-contract.md), and [evaluation fixtures](cases.json). Project files are MIT-licensed. Manufacturer documents and marks remain with their owners; no third-party manual is redistributed.
