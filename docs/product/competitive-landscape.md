# Competitive landscape

## Purpose and limitations

This is a directional view of products and projects with adjacent health interoperability, FHIR, EHR, or health-platform capabilities. It is not a feature-by-feature audit, a procurement recommendation, or evidence that HealthRecordLoom has achieved differentiation.

The products below operate at different layers. Any detailed comparison should be rechecked against current first-party documentation and the actual needs of confirmed consumers.

## Relevant products

| Product | Public positioning relevant to this space | Overlap to consider | Questions for HealthRecordLoom |
|---|---|---|---|
| [HAPI FHIR](https://hapifhir.io/) | Open-source FHIR implementation and server capabilities. | Standards-based health-data exchange and FHIR resources. | Which reusable longitudinal and terminology concerns are needed beyond a FHIR server implementation? |
| [Medplum](https://www.medplum.com/) | Healthcare platform built around FHIR. | Health-data platform and interoperability workflows. | What shared components are required independently of a complete healthcare platform? |
| [OpenMRS](https://openmrs.org/) | Open-source medical record system. | Longitudinal clinical records and healthcare workflows. | How can a reusable interoperability capability remain distinct from an EHR or medical-record system? |

## Positioning hypotheses to test

- Shared longitudinal context and terminology mapping may reduce duplicated work across consumers.
- Provenance and transformation traceability may be important for clinical-data trust.
- FHIR adapters may be useful when they satisfy concrete consumer contracts.
- The capability may complement existing EHRs, FHIR servers, and health platforms rather than replace them.

These are hypotheses, not established advantages.

## Required validation

- Identify concrete consumers and the health-data workflows they share.
- Compare actual requirements and data contracts, not only product descriptions.
- Determine which terminology and timeline primitives are genuinely reusable.
- Validate the smallest suitable distribution form with maintainers.
- Recheck current first-party documentation before making detailed competitive claims.

## Sources

- [HAPI FHIR — official website](https://hapifhir.io/)
- [Medplum — official website](https://www.medplum.com/)
- [OpenMRS — official website](https://openmrs.org/)
