# Job — UUID Generator dependency facet

**Status:** Target dependency facet only; not a complete artefact public contract, implementation or release. The respective approved conceptual design remains authoritative (architecture repository, `docs/capabilities/job/capability-record.md`). Other public interfaces are outside this scoped reconciliation.

## UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for owned opaque identifiers. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.

## Recruitment position-query and position-revision facet (compatibility 1)

Additive read-only target of the approved Job design, §3.1. Existing UUID and composition facets are unchanged. The following server service is callable without Nuxt; use the existing GET /api/job/positions/{id}, /positions/{id}/revisions/{revisionId}, /positions/{id}/requirements equivalents. No new route or write permission.

```ts
export namespace JobPositionReadV1 {
  export type Scope = { installationId:string; tenantId:string; ownerGroupId:string }
  export type Context = { scope:Scope; correlationId:string; purpose:string } // trusted scope
  export type PositionRef = { scope:Scope; positionId:string }
  export type RevisionRef = PositionRef & { revisionId:string }
  export type SourceRef = { source:string; id:string; revision:string }
  export type CriterionGroup = { id:string; importance:'essential'|'desirable'; alternatives:readonly {
    kind:'skill'|'qualification'|'professional-registration'|'experience'|'other';
    description:string; reference?:SourceRef; level?:string; jurisdiction?:string; durationMonths?:number
  }[] }
  export type Edition = { ref:RevisionRef; title:string; criteria:readonly CriterionGroup[];
    standing:'available'|'suspended'|'retired'|'unactivated'; effectiveFrom:string; effectiveUntil?:string;
    qualificationStatus:'current'|'historical'|'unknown' }
  export type Result<T> =
    | { state:'complete'; value:T; observedAt:string; asOf:string; revision:string }
    | { state:'partial'|'stale'; value?:T; observedAt:string; asOf:string; limitations:readonly string[] }
    | { state:'none'|'concealed'|'denied'|'unavailable'|'unknown'; code:string; correlationId:string }
  export interface Service {
    getPosition(c:Context,q:PositionRef & {asOf?:string;purpose:'historical'|'new-use'}):Promise<Result<Edition>>
    getPositionRevision(c:Context,q:RevisionRef):Promise<Result<Edition>>
    getPositionRequirements(c:Context,q:PositionRef & {revisionId?:string;asOf?:string;purpose:'historical'|'new-use'}):Promise<Result<Edition>>
  }
}
```

The projection is the approved effective edition (not the full private record); no effective edition is `none`. Draft content is excluded from this facet. Caller authority comes from trusted IAM, not this context's input; require job.read and job.history for named historical revisions; cross-owner disclosure requires explicit current source grant. The actual source scope must match. For new-use resolve current effective edition, require available standing and current qualification source; historical/as-of/revision-qualified content cannot establish current standing. Criteria preserve ordered groups (0–50), AND of essential groups, OR within each group (1–10 alternatives); no inference about a person's eligibility. Complete results carry actual immutable edition and observation; no empty-success substitution on denied/unavailable/unknown. On concealed return indistinguishable absence externally. UTC instants, half-open intervals, current permission on historical reads. Recheck before consequential new use; source events are invalidations, not authorisation. Recruitment pins the source revision and owns selection, never a Job write. Doubles reproduce unavailable, suspended, retired, no edition, historical, partial and cross-scope refusals. This is a target facet, not implementation acceptance.
