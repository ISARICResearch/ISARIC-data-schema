# ISARIC 3.1 Schema

*PartOf*: [1.03_ISARIC31](./README.md)

Schema for ISARIC 3.1, supersedes FHIR standard specified in [ISARIC
3.0](../1.01_ISARIC3)

The schema will comprise a core wide schema, an extended long attribute schema,
and an extended long event schema. All types are string unless stated otherwise.
All dates, unless otherwise indicated, are of string type, with dates represented
as either a full ISO date time (YYYY-MM-DDThh:mm:ss), a full ISO date (YYYY-MM-DD)
 a partial date with the month (YYYY-MM) or
the year YYYY. The schema design follows the
[entity-attribute-value model](https://en.wikipedia.org/wiki/Entity%E2%80%93attribute%E2%80%93value_model)
that allows flexible schema extensions.

## Attribute definitions

The attribute definition table will contain attribute parameters such as name,
description, units, standardised codes (SNOMED, ICD) for attributes that are *not*
present in ARC. The column names for this attribute table should match ARC:
https://github.com/ISARICResearch/ARC. In almost all cases, all attributes should
be included in ARC, as ARC should be updated to include those not currently present.

## Core wide schema

The core wide schema should be **considered final**, with only minor
modifications (usually additions) allowed. Only variables that are expected to
be present for most patients should be added, such as demographic information.
Sparse indicator (Y/N/NK) information such as comorbidities or symptoms should
be in the extended schema. The core schema must use variable names from ARC
1.1.1, which was the most current schema at the time of writing.

### Metadata

- `subjid`: Patient Identification Number (PIN). This should not be considered
  to a patient, as patients may receive a new PIN upon subsequent encounters
  with the healthcare system. If this does not uniquely identify a patient,
  another table `relsub` will be provided that maps patient keys to unique
  identifiers
- `siteid`: Site ID that collected the data for the patient.
- `dataset_id`: Dataset ID that patient belongs to.
- `dataset_disease`: Disease or syndrome corresponding to the primary reason for the data collection (same for each patient in the dataset).

### Demographics

- `demog_sex` (enum): Sex at birth, one of `Male`, `Female`, `Other`, `Unknown`
- `demog_age_days` (unsigned int): Age in days; age in years should be converted to days by multiplying by 365.
- `demog_country_iso3`: Country of enrolment, must be a valid ISO 3166-1 alpha-3 country code.

### Healthcare encounter reason and date

- `pres_adm` (enum): Admitted to hospital, one of `Yes`, `No`, `Unknown`
- `pres_date`: Most recent presentation/admission date at this facility

### Outcome

- `outco_outcome` (enum): Outcome, one of `Discharged alive`, `Still hospitalised`,
  `Transfer to other facility`, `Death`, `Palliative care`, `Discharged against medical advice`,
  `Alive, not admitted`, `Hospitalised`
- `outco_date`: Outcome date

## Long schema

The long schema contains everything not in the core wide schema. Some of these
attributes will occur only **once** per (subjid, attribute) combination, while
others will be **repeated**. Usually attributes belonging to the *presentation*
and *outcome* appear once per subject ID (subjid).

- `subjid`: Patient PIN, see above
- `dataset_id`: Dataset ID that patient belongs to.
- `event_id`: ID to link together attributes which belong to a single event (e.g. the name, dosage, location of a medication being delivered)
- `phase` (enum): Healthcare encounter phase when event occurred, one of
  `presentation`, `pre_observation`, `during_observation`, `follow_up`, `outcome`
- `attribute`: Attribute name. Where a attribute with the same or substantially
  similar semantics exist in ARC, that attribute name **must** be used.
- `attribute_unit`: Unit of the attribute being recorded. Should be NULL if the
attribute has no unit.
- `arcver`: Version of ARC that the attribute belongs to. Should be NULL if
  attribute is not present in any ARC version
- `value`: Value corresponding to the attribute. Where the attribute is a date ( e.g. enrolment date),
  the date should be recorded both in `value` and `date`. Note that attributes
  with values Y/N/NK should be mapped to a `value` using a string type as these
  attribute mappings may be extended in the future to allow separate codes like NA.
- `value_num` (float): Numerical column used for recording measurements such as
  temperature, blood pressure, heart rate
- `reldate_adm` (int): Relative day since admission
- `date`: Date of event
- `duration`: Duration of event in days
- `attribute_status` (enum): Use to indicate missing data and the reason for missingness. 'VAL' indicates that the data was collected and is present in the 'value' or 'value_num' field. One of `VAL`, `UNK`, `NI`, `NASK`, `NA`

During export, a subset of the table that corresponds to attributes that appear
only once per subjid is converted into wide format and merged with the core wide
schema to allow easier access by data scientists and clinicians.
