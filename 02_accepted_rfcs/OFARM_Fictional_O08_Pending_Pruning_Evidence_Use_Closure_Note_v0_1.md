# OFARM evidence use for one fictional O08 pruning claim · v0.1

One fresh, separately issued operator report may support one ordinary citation
for the fictional allegation below at `PENDING_REVIEW`. It establishes only
what the operator reported. This note supplies no report.
**Physical execution and completion remain unverified.**
This use cannot establish whole-field coverage, promote the claim or change
current farm state.

## The fictional case

`O08` is the local label for the pruning allegation in this table.
`party:natural` identifies the fictional submitter who would later relay
the operator’s report. These identifiers apply only to this case.

| Part of the allegation | Required match |
| --- | --- |
| Operation | Pruning (`PRUNE / PRUNING`), alleged to have occurred (`PERFORMED / OCCURRENCE`) |
| Performer | `party:performer-fictional/r1` acting as `OPERATOR` |
| Field and extent | `field:F/r1`, `extent:E/r1`, west edge only (`WEST_EDGE_ONLY`) |
| Method and plant part | `method:row-selective-pruning/r1`, `plant-part:canopy/r1` |
| Alleged work interval | 7 May 2026, 17:10–18:25 UTC |

In this table, `/r1` identifies the selected revision of each record. The
[execution report](../03_machine_contracts/schemas/agronomic/OFARM_ExecutionRecordPayload_schema_v0_1.json)
itself must have `recordClass` of `OPERATION_CLAIM`, `recordState` of `CLAIMED`
and `OPERATOR` at `/actor/roleAtCapture`. Both `/actor/actorPartyRef` and
`/actor/operatorPartyRef` must hold the party ID `party:performer-fictional`
without the revision suffix. For this operator-only report, leave
`/actor/contractorPartyRef` absent. Refuse any conflicting contractor attribution.
Preserve the fictional origin. Keep the alleged work interval, reporting
time, capture time and later assertion time separate.

## Who decides and when the rule takes effect

On 21 December 2026 the OFARM project owner took responsibility as the
evidence-use decision maker for this case alone and conditionally adopted
v0.1. That role covers which source may support this pending claim. It
carries no power to verify the occurrence or grant farm access.

Formal acceptance occurs only when the owner expressly authorizes acceptance
of this version and scope at an exact revision of [OFARM PR #58](https://github.com/samovers/OFARM/pull/58)
and that revision merges into OFARM’s default branch. Until then this rule
cannot establish eligibility. The active baseline retains precedence.

Before relying on the rule, independently check both records below.

1. **Authority and decision.** Authenticate the original, dated owner
   decision. Check who held responsibility for OFARM source decisions at
   that time against the project’s original stewardship records. For a
   delegation, verify the grant from an authorized steward, its recipient,
   scope and effective dates. The case mandate is the authorized owner’s
   express assumption of responsibility for this use. One original can
   record both that mandate and the decision. Match the report class,
   intended use and limits to that decision.
2. **Acceptance.** Retrieve the owner’s separate express authorization for
   the exact PR revision. Compare it with the repository’s merge record and
   the actual bytes accepted on the default branch. Bind the dated decision
   and approval to v0.1, the accepted commit, this file’s path and its
   SHA-256 digest. Neither the note, an index entry, repository access nor
   a merge on its own proves authorization.

## Evidence and permissions

1. Independently select the original report by issuer, issuance time, ID,
   revision, SHA-256 of the original bytes and canonical value digest.
2. In [AssertionRecord v0.1](../03_machine_contracts/schemas/core/OFARM_AssertionRecord_schema_v0_1.json),
   this case uses `OPERATION_CLAIM_ASSERTION` with `party:natural` as
   `assertedByPartyRef`. For this use, the citation in `evidenceRefs` and the
   report reference in `executionRecordPayloadRefs` must resolve to the same
   protected original and revision. Matching strings alone are insufficient.
3. Bind the performer, extent and a fresh work specification to their exact
   revisions. The specification must identify the selected report revision.
   Independently select that same revision for the claimed occurrence and
   again for the occurrence in the work specification. Verify both context
   uses against protected source records. They require no new assertion
   fields. Repetition adds no corroboration.
4. At evaluation and again when the action takes effect, require a field
   grant for the submitting party’s action on the field and separate
   record-use permission for the cited revision at the citation and both
   context uses. This rule grants neither permission.

## Refusal and missing evidence

Refuse conflicting bytes, performer, role or work facts, including the same
party acting as `CONTRACTOR`. Compare the cited report with the independently
checked submission act by both identity and content. Refuse the act, any
alias or renamed copy, a copy of the proposed assertion or any substituted
original. Refuse an excluded use or a use lacking required corroboration.

If authority, the decision, express acceptance, capture role, independent
selection or a protected read is missing or unverifiable, leave the affected
duty `NOT_EVALUATED`. Preserve independent `FAIL` findings. Unresolved
eligibility leaves the public validation payload `null`.

A pass settles only this citation’s permitted use. Saving a pending claim
still requires the complete domain verdict, sign-in for the same request,
authorization and transaction checks. See [Constitution §11](../00_active_baseline/OFARM_Reference_Model_and_Artifact_Constitution_RC2_1.md#11-commit-classes-and-promotion-law)
and [Quantity-Bearing Intervention and As-Applied RFC §6.2](OFARM_Quantity_Bearing_Intervention_and_As_Applied_RFC_v0_1.md#62-assertionrecord).

## Illustrative draft mapping only

The [typed operation example in draft #47](https://github.com/samovers/OFARM/tree/a343920df53a7a85aecd6ec910c644fe245f5dc6/03_machine_contracts/drafts_non_default/assertion_record_submission/complete_typed)
illustrates the same relationships. These paths are non-normative. They are
not fields of AssertionRecord v0.1. This rule neither requires nor adopts
that draft. Omitting this mapping changes none of the checks above.

| Use | Example draft path |
| --- | --- |
| Ordinary citation | `/evidenceBindings/0` |
| Declared report | `/assertionBody/executionRecordPayloadBindings/0` |
| Claimed occurrence | `/assertionBody/proposition/body/activityInstance` |
| Occurrence in the work specification | `/assertionBody/proposition/body/workSpecification/activityInstance` |
