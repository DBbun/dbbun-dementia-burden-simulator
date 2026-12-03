# FHIR demonstration export: validation record (dementia simulators)

Checked 2026-12-02 with the official HL7 FHIR validator (`validator_cli.jar` version 7.0.8, from the HL7 `org.hl7.fhir.core`
releases), against FHIR R4 (4.0.1), with terminology checking on (terminology server https://tx.fhir.org).

Command:

    java -jar validator_cli.jar samples/*.json -version 4.0.1 -ig defs

- `samples/`: the `fhir_demonstration.json` of each of the three public dementia simulators
  (PMC13017666, PMC13612328, PMC13063673).
- `defs/`: the StructureDefinitions and CodeSystems from `fhir_demo.build_definitions()` (shipped in each bundle as
  `fhir_definitions.json`).

Result: all 3 files: **0 errors**.

| Simulator | Errors | Warnings | Notes |
|---|---|---|---|
| PMC13063673 (medication-process burden, Germany) | 0 | 61 | 21 |
| PMC13612328 (Zarit Burden Interview, Qatar) | 0 | 54 | 19 |
| PMC13017666 (burden, hours and depressive symptoms, Puerto Rico) | 0 | 51 | 18 |

The same files before the standard codes were added also passed (0 errors; 73, 64 and 59 warnings). The warnings are
best-practice notes expected for a non-clinical demonstration: no narrative text (`dom-6`), no `performer` or
`effective[x]` on the Observations, DBbun's own code systems have no published content, and the Provenance activity
and agent have text but no standard code.

## Standard codes (added 2026-12-02)

Each code was confirmed on tx.fhir.org the same day (SNOMED CT International Edition 2026-07-01; LOINC 2.83) and
was accepted by the validator with terminology checking on.

| Where | System | Code | Meaning |
|---|---|---|---|
| Group (study population), role | SNOMED CT | 133932002 | Caregiver |
| Group (study population), condition of the person cared for | SNOMED CT | 52448006 | Dementia |
| Observation, 15-item Geriatric Depression Scale total | LOINC | 48545-8 | Geriatric depression scale (GDS) short version total |

The Observations point to the Group as their subject. The Group is descriptive (`actual` = false, no members): it
describes a published paper's sample, and no patient is involved. A LOINC code names the instrument; the value is a
sample-level figure (for example a mean) or a model result, as each Observation's note says.

Not coded, because no matching standard code exists: the Zarit Burden Interview (22-item and short forms) and the
Neuropsychiatric Inventory Questionnaire (NPI-Q) have no LOINC codes in LOINC 2.83, and percentages, gaps and cost
figures from a paper have no standard clinical code. These values keep DBbun's own codes.

Not claimed: US Core or USCDI+ profile conformance, testing with any health-record system, clinical validity, or
certification.
