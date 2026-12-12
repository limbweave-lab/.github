# Public publication policy

This repository and the linked project website are public presentation surfaces, not engineering sources of truth.

## Allowed content

- High-level project purpose and broad research domains.
- Original diagrams and illustrations created specifically for public presentation.
- Links to artifacts that have been explicitly reviewed and released.
- General engineering principles that do not disclose implementation details.

## Restricted content

Do not publish without a separate explicit review:

- Private repository names or links, internal issue and pull-request references, branch names, commit identifiers, dashboards, or workspace links.
- Credentials, tokens, cookies, private keys, service endpoints, network addresses, logs, or operational configuration.
- Detailed designs, CAD files, PCB layouts, pin maps, wiring details, bills of materials, supplier identifiers, prices, or procurement records.
- Experimental datasets, participant information, personal information, images, audio, or biometric-like data.
- Unpublished research, invention disclosures, patent drafts, or material whose ownership or publication status is unresolved.
- Claims of validated performance, certification, safety, availability, or readiness without separately reviewed public evidence.

## Evidence language

Keep these evidence levels distinct:

1. **Concept** — a proposed direction or design idea.
2. **Simulation** — a result produced by a model under stated assumptions.
3. **Bench** — a result observed in a controlled test setup.
4. **Field** — a result observed in the intended real-world environment.

One level must not be presented as proof of a higher level.

## Review checklist

1. Write public copy specifically for this repository; do not copy private project files wholesale.
2. Review every link and confirm that its destination is intentionally public.
3. Scan the complete proposed change for secrets, personal data, private repository references, and internal identifiers.
4. Check Git history and generated assets, not only the visible page.
5. Publish only after the content owner has reviewed the exact public change.
