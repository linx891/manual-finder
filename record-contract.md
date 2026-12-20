# Interchange record

```json
{
  "status": "verified",
  "identity": {
    "brand": "Brand",
    "model": "Exact model",
    "market": "TW",
    "revision": null
  },
  "documents": [{
    "kind": "owner_manual",
    "source_url": "https://manufacturer.example/manual",
    "locator": "Section or page",
    "coverage": "Scope verified in the source",
    "verification_date": "YYYY-MM-DD"
  }],
  "rules": [{
    "code": "OE",
    "meaning": "Manufacturer's meaning in your own words",
    "action_level": "service_only",
    "user_action": null,
    "conditions": [],
    "document_index": 0
  }]
}
```

Statuses: `verified`, `identity_required`, `ambiguous`, `not_found`. Use no rules for unverified statuses. A verified record may contain zero rules. Document kinds: owner_manual, troubleshooting, maintenance_manual, service_manual, parts_diagram, safety_bulletin, other. Action levels: user_check, service_only. Use null when source does not state revision or no user action is supported. Use separate records where rules change by locale/revision. Never fall through between brands or close-looking model strings.
