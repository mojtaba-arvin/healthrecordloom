# HealthRecordLoom capability documentation

This directory records the shared health-record interoperability capability concept associated with HealthRecordLoom. It describes longitudinal health context, terminology mapping, FHIR interoperability, provenance, boundaries, and unresolved validation questions.

## Documents

- [Capability overview](overview.md) — problem context, reusable capability areas, and potential consumers.
- [Capability scope and boundaries](scope.md) — included health-data concepts, exclusions, privacy, and interoperability requirements.
- [Competitive landscape](competitive-landscape.md) — directional comparison with HAPI FHIR, Medplum, and OpenMRS.
- [Naming status](naming.md) — current provisional working identity and outstanding checks.
- [Discovery questions](discovery-questions.md) — questions about maintainership, consumers, contracts, conformance, and distribution.

## Current status

HealthRecordLoom documents a shared interoperability capability rather than a standalone EHR or patient-record service. Its accountable maintainer, actual consumers, stable versioned contract, compatibility policy, and distribution form remain unresolved.

No package, SDK, adapter, service, central patient database, storage, provider, data model, deployment, implementation, or release decision is recorded here.

## Documentation principles

- Preserve longitudinal clinical and temporal context.
- Distinguish source data from normalized terminology and derived summaries.
- Make provenance and transformations traceable.
- Treat patient information as sensitive and respect authorization and purpose limits.
- Keep clinical decisions and patient care under qualified human responsibility.
- Do not publish private planning metadata, internal identifiers, or unrelated project information.
