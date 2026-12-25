# Capability scope and boundaries

## Scope statement

HealthRecordLoom documents reusable health interoperability capabilities for longitudinal encounter, observation, medication, allergy, test, procedure, care-plan, and outcome timelines, with terminology mapping, FHIR adapters, and provenance.

The scope below describes capability areas and product requirements to validate. It is not an architecture or implementation decision.

## Included capability areas

### Longitudinal health context

- Relate encounter and care-episode context to relevant clinical events.
- Organize observations, measurements, and test results with their temporal and status context.
- Represent medication and allergy information with relevant source and lifecycle context.
- Include procedures, care plans, and outcomes where supported by authorized records.
- Preserve the distinction between recorded facts, normalized concepts, and derived summaries.

### Terminology mapping

- Relate clinical concepts across terminology systems where a valid mapping exists.
- Preserve mapping source, version, status, and limitations.
- Represent ambiguous, partial, or unmapped concepts explicitly.
- Avoid treating a terminology mapping as proof that two clinical concepts are fully equivalent.

### Standards-based interoperability

- Describe FHIR-oriented adapters for confirmed consumer needs.
- Preserve the source and target context of an exchange.
- Make version and compatibility requirements explicit once validated by consumers.
- Avoid assuming that a single standard or profile covers every consumer workflow.

### Provenance and traceability

- Preserve where health information originated.
- Record relevant transformations and terminology mappings.
- Make missing, stale, malformed, or conflicting information visible.
- Support traceability from a longitudinal view back to source records.

## Explicit exclusions and boundaries

- **Electronic health record:** the capability is not defined as a standalone EHR.
- **Central patient database:** no shared central patient database is established by this concept.
- **Clinical decision support:** the capability does not diagnose, prescribe, or recommend treatment.
- **Patient identity authority:** no cross-system patient identity resolution policy is established here.
- **Unreviewed clinical conclusions:** normalized records and timelines do not replace qualified clinical judgment.
- **Distribution commitment:** package, SDK, adapter, service, or other distribution form remains unresolved.
- **Standards commitment:** no specific FHIR release, profile set, terminology service, or supported runtime is selected.

## Privacy, security, and data requirements to validate

- Lawful authority and purpose for processing patient information.
- Patient and organization authorization boundaries.
- Data minimization, retention, deletion, and access controls.
- Tenant and customer separation where multiple organizations are involved.
- Auditability and provenance for sensitive data transformations.
- Safe handling of malformed, incomplete, stale, or conflicting clinical records.

These are requirements to investigate, not claims that a particular control or compliance posture has already been implemented.

## Interoperability and conformance requirements to validate

- Supported clinical concepts and timeline semantics.
- Terminology mapping governance and versioning.
- FHIR version and profile requirements for confirmed consumers.
- Adapter compatibility and deprecation expectations.
- Representative conformance fixtures and consumer-facing acceptance tests.
- Handling of unknown, unmapped, or ambiguous terminology.

## Open ownership and distribution questions

The canonical maintainer, at least two concrete consumers, stable versioned contract, supported runtimes, dependency policy, conformance fixtures, compatibility guarantees, and smallest suitable distribution form remain unresolved. They should be validated with concrete consumers before being recorded as decisions.
