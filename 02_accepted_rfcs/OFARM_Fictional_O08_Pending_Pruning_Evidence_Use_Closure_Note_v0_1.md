# OFARM evidence use for one fictional O08 pruning claim · v0.1

## Decision and effective date

On 21 December 2026 the OFARM project owner took responsibility as the
evidence-use decision maker for this case alone and conditionally adopted
v0.1. This rule takes effect only when a change expressly approved to accept
this version and scope merges into OFARM’s default branch. Until then it
cannot establish eligibility. This note is subordinate to `00_active_baseline/`.

## What one report could support

One fresh, separately issued fictional `ExecutionRecordPayload` of class
`OPERATION_CLAIM` and state `CLAIMED` may support one ordinary citation for
the following allegation at `PENDING_REVIEW`. The report would establish
only what the operator reported. This rule supplies no report.

| Part of the allegation | Required match |
| --- | --- |
| Operation | O08 `PRUNE / PRUNING`, `PERFORMED / OCCURRENCE` |
| Performer | `party:performer-fictional/r1` acting as `OPERATOR` |
| Field and extent | `field:F/r1`, `extent:E/r1`, `WEST_EDGE_ONLY` |
| Method and plant part | `method:row-selective-pruning/r1`, `plant-part:canopy/r1` |
| Alleged work interval | 7 May 2026, 17:10–18:25 UTC |

The report itself must record `OPERATOR` at `/actor/roleAtCapture` and
`party:performer-fictional` at both `/actor/actorPartyRef` and
`/actor/operatorPartyRef`. Preserve the fictional origin. Keep the alleged
work interval, reporting time, capture time and time of the later assertion
by `party:natural` separate.

**Physical execution and completion remain unverified.** This use cannot
establish whole-field coverage, promote the claim or change current farm
state. See [Constitution §11](../00_active_baseline/OFARM_Reference_Model_and_Artifact_Constitution_RC2_1.md#11-commit-classes-and-promotion-law)
and [Quantity-Bearing Intervention and As-Applied RFC §6.2](OFARM_Quantity_Bearing_Intervention_and_As_Applied_RFC_v0_1.md#62-assertionrecord).

## Independent selection and permissions

1. Verify the original, effective OFARM mandate or delegation covering the
   decision maker and this use. Independently bind the dated decision, source
   class, use and limits to this rule’s accepted version, source commit, path
   and SHA-256 digest.
2. Independently select the report for `/evidenceBindings/0` by issuer,
   issuance time, ID, revision, SHA-256 of the original bytes and canonical
   value digest. The citation and `/assertionBody/executionRecordPayloadBindings/0`
   must identify and resolve to the same protected original.
3. Bind the performer, extent and a fresh work specification to their exact
   revisions. The specification must identify that report revision. Select
   each use of the same revision independently at
   `/assertionBody/proposition/body/activityInstance` and
   `/assertionBody/proposition/body/workSpecification/activityInstance`.
   Repetition adds no corroboration.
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

If the mandate, effective decision, capture role, independent selection or
protected read is missing or unverifiable, leave the affected duty
`NOT_EVALUATED`. Preserve independent `FAIL` findings. Unresolved eligibility
leaves the public validation payload `null`.

A pass settles only this citation’s permitted use. Saving a pending claim
still requires the complete domain verdict, sign-in for the same request,
authorization and transaction checks.
