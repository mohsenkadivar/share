# REP10 GoldenGate Project — Technical Handoff

**Purpose:** Context for another technical assistant or engineer continuing REP10.
**Status:** Design review / pre-implementation. Supplied SQL and Replicat parameters are NOT approved for execution.
**Updated:** 2026-12-28

> This repository is public. This handoff omits internal hostnames, IP addresses, passwords, tokens, and connection secrets. Do not add credentials or production-sensitive data here.

## 1. Objective and sequence

Implement GoldenGate Microservices 21.21 replication for three source tables into three _TEST target tables, in this order:

1. Create empty test destination tables matching the original destination structures and intended constraints/indexes.
2. Load the initial baseline according to the user's mapping document.
3. Validate counts, mandatory values, key uniqueness, lookup resolution, and sample mappings.
4. Only after baseline validation, configure and start Replicat REP10.
5. Test inserts, updates, versioning/deactivation, and error handling before any production rollout.

Keep test and production phases separate.

## 2. Objects and environment

Source:
- PDB: RITON_INO
- Schema: CUSTOMER_DEVELOPMENT
- Tables: CUSTOMERS, IRANIANREALCUSTOMERDETAILS, FOREIGNREALCUSTOMERDETAILS

Target:
- PDB: DEVELOP
- Schema: PASARGADINSURANCEDB
- Original tables: SHAKHS, SHAKHSHAGHIGHI, SHAKHSHOGHOOGHI
- Test tables: SHAKHS_TEST, SHAKHSHAGHIGHI_TEST, SHAKHSHOGHOOGHI_TEST

Platform: Oracle Database 19c; Oracle GoldenGate 21.21 Microservices.

## 3. Source table facts

CUSTOMERS important columns:
ID (identity, PK), ACTIVE, CUSTOMERTYPE, REALCUSTOMERTYPE, COUNTRYID, CREATEDBYUSERID, CREATEDDATETIME, MODIFIEDBYUSERID, MODIFIEDDATETIME, LEGALNATIONALID, REALCUSTOMERNATIONALID, BRANCHCODE, PARENTID, HISTORYVERSION, BUSINESSID, INQUIRYVERSION, ACCOUNTINGGROUPID, and personal/company attributes.

IRANIANREALCUSTOMERDETAILS:
ID (identity, PK), NATIONALCODE (NOT NULL), NATIONALCARDSERIALNUMBER, BIRTHCERTIFICATENUMBER, BIRTHCERTIFICATESERIES, CITYBIRTHPLACEID, CITYISSUEPLACEID, CUSTOMERID (NOT NULL), audit columns, BUSINESSID.

FOREIGNREALCUSTOMERDETAILS:
ID (identity, PK), PASSPORTNUMBER (NOT NULL), FIDACODE, CUSTOMERID (NOT NULL), audit columns, BUSINESSID.

Both detail tables reference CUSTOMERS through CUSTOMERID in the source model. Do not infer any additional relationship between the two detail tables.

## 4. Explicit user mapping rules

### SHAKHS_TEST

- Source CUSTOMERS.ID maps to target CUSTOMERID.
- Target SHAKHS_TEST.ID is generated on target. Never copy source CUSTOMERS.ID into target ID.
- FAAL=0 means active; FAAL=1 means inactive.
- NOESHAKHS=0 for natural persons (CUSTOMERTYPE=10); NOESHAKHS=1 for legal persons (CUSTOMERTYPE=20).
- VERSION=0.
- SHOMAREHSHENASAI, PATH, SHAKHSGHABLI, VAHEDBIMEHSABTKONANDEH, TRACECODEBM, SHAKHSROOTID, TMP, CODEYEKTABIMEHMARKAZI are NULL.
- CREATEDAT=CREATEDDATETIME; UPDATEDAT=MODIFIEDDATETIME.
- For initial baseline, TARIKHSABT=CREATEDDATETIME.
- GOROOHHESABDARI=ACCOUNTINGGROUPID.
- SHOMAREHMELLI: legal -> LEGALNATIONALID; natural -> REALCUSTOMERNATIONALID.
- CODESHOBEH=BRANCHCODE.
- SHOMAREHEGHTESADI=ECONOMICNUMBER.
- CUSTOMERHISTORYID=HISTORYVERSION.
- REQUESTID=BUSINESSID.
- Target BUSINESSID is unused / NULL under current mapping.
- ISCONFIRMEDBM=1 when INQUIRYVERSION IS NULL; otherwise 0.
- MELLIAT: when REALCUSTOMERTYPE=30, resolve KESHVAR_TEST.ID where CODE='UNKNOWN'. For real types 10 or 20, resolve source COUNTRIES.CODE from COUNTRYID, then match target KESHVAR_TEST.CODE.
- KARBARSABTKONANDEH: resolve CREATEDBYUSERID for insert/baseline or MODIFIEDBYUSERID for update against active KARBAR_TEST.USERNAME.
- KARBARASLI uses the same resolved user ID.
- If a required lookup has no unique valid match, report/reject that row. Never invent a surrogate ID.
- On update, deactivate the previous active target version (FAAL=1) and insert a new active version (FAAL=0).
- SHAKHSAVALIE: INSERT -> NULL; UPDATE -> smallest existing target SHAKHS_TEST.ID for that CUSTOMERID.
- PEDAR: resolve active target SHAKHS_TEST.ID for the parent whose CUSTOMERID=CUSTOMERS.PARENTID. If no active parent exists, report unresolved; never substitute source parent ID.

### Detail tables

The user's mapping document is authoritative for mappings into SHAKHSHAGHIGHI_TEST and SHAKHSHOGHOOGHI_TEST. Where a destination column has no source mapping, set it to NULL for now, unless a NOT NULL constraint prevents it; report the conflict. Do not invent joins or infer mappings merely because column names look similar.

## 5. Original target constraints that matter

### SHAKHS
- ID is target-generated; primary key.
- FAAL, KARBARSABTKONANDEH, MELLIAT, NOESHAKHS are NOT NULL.
- Existing check constraint requires SHOMAREHMELLI to be non-null.
- Unique constraints/indexes exist on BUSINESSID and REQUESTID; additional indexes include customer/history and a function-based active-root uniqueness rule.
- Foreign keys reference lookup/user tables and other destination entities.
- Existing checks constrain CODESHOBEH and PEDAR for NOESHAKHS=0. These may conflict with the explicitly requested BRANCHCODE and parent mappings for natural persons. Do not silently drop or bypass checks; surface the conflict and decide whether mapping, data, or test-only constraints should change.
- KARBARSABTKONANDEH and KARBARASLI must resolve to valid KARBAR_TEST rows.
- MELLIAT must resolve to a valid KESHVAR_TEST row.

### SHAKHSHAGHIGHI
- ID is PK and references the corresponding target SHAKHS_TEST.ID (original FK disabled NOVALIDATE).
- NAAM, NAAMKHANEVadegi, JENSIAT are NOT NULL.
- Numeric city columns include SHAHRMAHALSODOOR and SHAHRMAHALTAVALOD; text place columns include MAHALSODOOR and MAHALTAVALOD. Confirm mapping from the user's document; do not guess.

### SHAKHSHOGHOOGHI
- ID is PK and references corresponding target SHAKHS_TEST.ID (original FK disabled NOVALIDATE).
- NAAM, SHOMAREHSABT, TABAGHEBANDI are NOT NULL.

## 6. Review findings on supplied SQL

The user's proposed DDL, procedures, and Replicat parameter file were reviewed, but are not safe to run yet:

1. SHAKHS_TEST DDL omits the original identity definition and does not reproduce all original indexes/constraints. It introduces a unique active-CUSTOMERID index, which is a new business rule and not equivalent to the original active-root uniqueness index. Confirm intended uniqueness before creating it.
2. In PRC_SYNC_SHAKHS, the parent lookup selected s.CUSTOMERID where target s.ID is required.
3. The procedure used KARBAR rather than the specified KARBAR_TEST.
4. ISCONFIRMEDBM was hardcoded to 0, contrary to the INQUIRYVERSION rule.
5. The supplied procedure populated both target BUSINESSID and REQUESTID from source BUSINESSID; current mapping says target BUSINESSID is NULL and REQUESTID gets source BUSINESSID.
6. Natural-person check constraints may conflict with requested CODESHOBEH and PEDAR mappings. Investigate before load.
7. PRC_SYNC_SHAKHSHOGHOOGHI uses incorrect target column names TARIKHTAKHSIS and NOESHENASEHMAALIA; actual columns are TARIKHTASIS and NOESHENASEHMAALIAT.
8. Required legal-person target columns must be populated or the row reported unresolved.
9. In PRC_SYNC_SHAKHSHAGHIGHI, ensure target detail ID is the generated corresponding SHAKHS_TEST.ID, not source CUSTOMERS.ID; required columns must be supplied.
10. The procedures query source schema tables directly from the target database. This only works if source objects are accessible in that database or through an explicitly configured database link. It will not work as written when source and target are on separate database servers.
11. Submitted Replicat maps only CUSTOMERS to all three target tables. There are no maps for changes to IRANIANREALCUSTOMERDETAILS or FOREIGNREALCUSTOMERDETAILS, so later changes to those tables will not independently invoke the detail procedures.
12. Validate GoldenGate SQLEXEC, FILTER, and EVENTACTIONS (IGNORE) syntax and transaction semantics against the installed 21.21 version before deployment.

## 7. Critical architecture question — unanswered

Are source PDB RITON_INO and target PDB DEVELOP separate databases, or is source schema CUSTOMER_DEVELOPMENT also available in the same database as target schema PASARGADINSURANCEDB?

This determines whether target-side procedures can query source tables directly, whether a database link is involved, or whether the Replicat design must pass source columns / use separate source-table maps. Do not assume co-location.

Long-term architecture documentation should assume source and target are separate servers, even if the current test environment happens to be co-located.

## 8. Next actions

1. Obtain the answer to the architecture question; do not ask the user to repeat mappings already recorded here.
2. Re-open and follow the authoritative mapping document, especially REP10_Mapping_Updated_FA.docx and REP10_SHAKHS_TEST_Mapping_Document_v0.2.docx. If file content is unavailable, retrieve it from the user's shared files instead of guessing.
3. Obtain and inspect REP10_TARGET_METADATA.txt, produced by the read-only target metadata extraction script. It contains original target DDL, indexes, constraints, triggers, and lookup metadata.
4. Produce corrected complete DDL for the three test tables, preserving intended target structure while explicitly resolving identity/sequence and constraint decisions.
5. Produce a baseline-load script with pre-checks, exception capture, rejected-row reporting, row counts, and post-load validation. Do not silently discard rows.
6. Only after baseline validation, finalize Replicat maps/procedures and test transactional behavior.

## 9. Working rules

- The user explicitly objects to invented relationships and speculative mapping. Never infer joins between source tables beyond relationships explicitly stated in the mapping document.
- The mapping document and user's direct clarifications are authoritative.
- If no source field exists for a target field, use NULL for now, subject to target NOT NULL constraints; report conflicts instead of inventing data.
- Do not repeatedly ask for information already present in the mapping document or this handoff.
- Explain exactly which module/object is being changed before proposing edits.
- Provide complete executable scripts when scripts are requested.
- Keep test and production phases separate.
- Never claim code is production-ready without validation evidence.
