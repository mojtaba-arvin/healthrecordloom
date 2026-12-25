# Capability overview

## Summary

HealthRecordLoom describes reusable health interoperability components for longitudinal encounter, observation, medication, allergy, test, procedure, care-plan, and outcome timelines, with terminology mapping, FHIR adapters, and provenance.

The concept is intended to help health software products exchange and interpret longitudinal information while preserving clinical context and traceability. It is a shared capability concept, not a central patient database or EHR.

## Problem context

Health information may be represented in different systems, formats, and terminology sets. A longitudinal view may need to relate:
- Encounters and care episodes.
- Observations, measurements, and test results.
- Medications and allergies.
- Procedures and clinical events.
- Care plans and reported outcomes.

The meaning of these records depends on their source, time, status, terminology, and relationship to a patient or care context. Interoperability requires more than moving fields between formats: it also requires preserving meaning, provenance, and the limits of what a record establishes.

## Capability concept

HealthRecordLoom aims to document reusable components and contracts for longitudinal health context, terminology mapping, standards-based exchange, and provenance. Consuming products remain responsible for their own patient relationships, authorization policies, clinical workflows, and care decisions.

The actual consumers and the smallest useful shared contract remain to be validated.

## Capability areas

- **Longitudinal timeline context:** relate encounters, observations, medications, allergies, tests, procedures, care plans, and outcomes over time.
- **Terminology mapping:** relate clinical concepts across terminology systems while preserving mapping context and limitations.
- **FHIR interoperability:** support standards-oriented exchange adapters where required by confirmed consumers.
- **Provenance:** preserve where information originated and how it was transformed or mapped.
- **Temporal and status context:** distinguish event time, recording time, status, and relevant lifecycle context.
- **Conformance and validation:** support consumer-facing examples and checks for consistent interpretation.

These are conceptual capability areas. They do not specify a database, service topology, programming language, FHIR version, terminology provider, deployment, or implementation.

## Potential consumers

The following are hypotheses, not confirmed adopters:

- Healthcare software product teams.
- Health-data interoperability and integration teams.
- Clinical application developers.
- Health platform maintainers working with longitudinal records.
- Teams building patient-facing or clinician-facing applications that need standards-based exchange.

Concrete consumers and maintainer commitments remain open questions.

## Expected value to validate

Potential value includes more consistent longitudinal context, less duplicated terminology and exchange logic, and improved traceability across health-data transformations. These outcomes must be validated with actual consumer evidence and representative conformance cases; no adoption or performance claim is made.

## Clinical and data boundary

HealthRecordLoom is an interoperability capability concept. It does not own a central shared patient database, act as an EHR, or make clinical decisions. Consuming products retain responsibility for patient authorization, clinical workflow, and care decisions.

See [Capability scope and boundaries](scope.md).
