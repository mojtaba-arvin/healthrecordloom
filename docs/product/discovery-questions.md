# Discovery questions

These questions identify evidence needed to validate the HealthRecordLoom shared-capability concept. They are intentionally open and do not prescribe an architecture or distribution form.

## Ownership and consumers

1. Who is the accountable maintainer for the shared capability?
2. Which concrete products or repositories need these health interoperability components today?
3. Which consumers have explicitly confirmed that they would adopt a shared contract?
4. Which longitudinal and exchange workflows are genuinely common across those consumers?
5. What maintenance commitment can the canonical owner make?

## Longitudinal record context

6. Which encounter and care-episode relationships are needed by the initial consumers?
7. Which observations, measurements, tests, and results should appear in a longitudinal timeline?
8. How should medications, allergies, procedures, care plans, and outcomes be represented over time?
9. How should event time, recording time, status, and corrections be distinguished?
10. What information must remain traceable to the original clinical record?

## Terminology mapping

11. Which terminology systems are required by confirmed consumers?
12. How are terminology versions and mapping sources identified?
13. How should partial, ambiguous, or one-to-many mappings be represented?
14. What governance is needed before a mapping is treated as clinically equivalent?
15. How should unmapped concepts and terminology changes be handled?

## FHIR and interoperability

16. Which FHIR releases, profiles, and exchange workflows are required?
17. Which adapters are genuinely reusable across consumers?
18. What differences between consumer profiles must remain explicit?
19. How should malformed, missing, stale, or unauthorized records fail?
20. What compatibility and deprecation expectations do consumers require?

## Provenance, privacy, and security

21. What provenance is needed for source records, transformations, and normalized concepts?
22. What lawful authority and purpose apply to each patient-data workflow?
23. How are patient, organization, and tenant boundaries maintained?
24. What retention, deletion, access, and audit requirements apply?
25. How can conformance testing use representative data without exposing private patient information?

## Contracts and adoption

26. What stable versioned contract is shared by the confirmed consumers?
27. Which supported runtimes and dependency policies are required?
28. What consumer-facing conformance fixtures and acceptance tests are needed?
29. Is a package, SDK, adapter, service, or another distribution form the smallest suitable option?
30. What evidence would justify a separately deployed service rather than a reusable library or contract?
31. How will consumer maintainers confirm adoption and report breaking-change impact?

## Evidence needed before stronger claims

Before documenting a stable shared contract or adoption claim, obtain:
- Explicit maintainer and consumer confirmation.
- Representative consumer workflows and fixtures.
- A repeatable conformance test suite.
- A documented compatibility and deprecation policy.
- Privacy, security, and clinical-data review appropriate to the use case.

Until then, consumer fit, stable contracts, and distribution remain unresolved.
