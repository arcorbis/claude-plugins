---
name: api-design
description: 'The HTTP API rules of the arcorbis repositories (owner decisions, 2026-12-08 and 2026-12-24). Use before designing, implementing, reviewing or testing an HTTP API: an endpoint, a route, a resource, a custom action, the domain a path starts with, computed figures, a state, a long-running operation, search and pagination, ETag and If-Match, Idempotency-Key, error responses, the OpenAPI contract, money fields, or the data access behind an endpoint.'
---
# api-design

These rules bind every HTTP API of the organization. They follow Google's API Improvement Proposals (AIP, https://google.aip.dev); each section names the AIPs it applies, and where it departs from one on purpose. A design or a review checks each section. A rule that does not fit is a question to the owner, never a silent exception.

## 1. Resources and verbs

AIP-121 (resource-oriented design), AIP-122 (resource names), AIP-131 to AIP-135 (standard methods), AIP-164 (soft delete).

- Collections are plural nouns under `/api/v1`. No path ends with a slash: `/api/v1/accounts`, never `/api/v1/accounts/`.
- `GET /<collection>` lists, paged. `QUERY /<collection>` searches (section 4). `POST /<collection>` creates and answers `201` with `Location` and `ETag`. `Location` is built by reverse resolution from a URL name per collection, never hard-coded. An idempotent replay answers the `ETag` of the stored snapshot.
- `GET /<collection>/{id}` reads one item. `PATCH` updates it partially.
- `DELETE` is a soft delete when the resource keeps a history: the row stays, with `delete_time` set, and `:restore` brings it back. It takes `If-Match`, may take declared query parameters such as `reason`, and answers `200` with the retired item and its `ETag`.
- A disposable resource with no history, such as an import draft, is deleted for good by `DELETE`. It still takes `If-Match` and answers `204`.
- A hard delete of a resource that keeps a history exists only in the admin, never in the API.
- There is no `PUT`. `PATCH` follows section 13.
- Public ids are opaque. A database primary key never appears in a path or a body.

## 2. Custom actions

- A verb that is not create, read, update or delete is a custom action, sent with `POST`, its verb after a colon (AIP-136):
  - on one item: `POST /<collection>/{id}:<verb>`, for example `POST /accounts/{id}:restore`;
  - on the collection: `POST /<collection>:<verb>`, for example `POST /transactions:import`.
- A verb is never a path segment: `/<collection>/{id}/<verb>` and `/<collection>/<verb>` are not used.
- Examples: `import`, `synchronize`, `restore`, `confirm`, `undo`. HTTP has no undelete verb: restoring a soft-deleted item is the action `restore`.
- A verb is in camelCase: `:restore`, `:batchCreate`.
- References: AIP-136 (custom methods) and AIP-164 (soft delete).

## 3. Long operations

- An action that finishes at once answers `200`.
- A long action answers `202 Accepted` with `Location: /api/v1/operations/{id}`.
- `GET /api/v1/operations/{id}` returns `status` (`pending`, `running`, `succeeded` or `failed`), and a `result` link or a `problem`.
- A second start while the same operation runs answers that running operation instead of starting another.
- Reference: AIP-151.

## 4. Search

Departs on purpose from AIP-160 (filter strings) and AIP-132 (`order_by`): filters and sort are structured fields of a `QUERY` body. Pagination follows AIP-158: `limit` is the page size and `cursor` the page token.

- Search uses the HTTP `QUERY` method on the collection: `QUERY /<collection>`, with a JSON body:
  - `q`: the text search;
  - `filters`: an object of declared field filters, for example `date_after`, `amount_min` or `include_retired`;
  - `sort`: a list of declared fields, with `-` for descending;
  - `limit` and `cursor`.
- The answer has the same page shape as `GET` of the collection. The cursor carries the query.
- `GET /<collection>` stays a plain paged listing, with no search parameter.
- The collection answers `Accept-Query: application/json`, and `Allow` lists `QUERY`.
- `QUERY` is safe and idempotent: no CSRF check, the same authentication and tenant scoping as `GET`.
- An unknown field, a bad value or an undeclared sort field answers `400` with a problem whose `errors` point into the body.
- The contract uses the OpenAPI 3.2 `query` operation, or the `x-query` extension while the tooling validates OpenAPI 3.1 only.
- Every proxy on the path must pass the `QUERY` method; a deployment checks it.

## 5. Concurrency

HTTP conditional requests (RFC 9110). AIP-154 (freshness validation), with the HTTP `ETag` header in place of an `etag` field. The reference implementation is arcorbis/budget#2014.

- A resource declares `version_field`. When it is set, every answer that carries one item sends a strong `ETag: "<version>"`: `GET`, the `201` of a create, `PATCH`, and conditional actions.
- `PATCH`, `DELETE` and conditional actions require `If-Match`:
  - a missing `If-Match` answers `428` `precondition_required`, checked before the `404`;
  - `If-Match` uses strong comparison and accepts a list of tags; a mismatch, a weak tag, `*` or unparseable text answers `412` `precondition_failed`.
- `If-None-Match` on `GET` uses weak comparison; a match, or `*` when the item exists, answers `304`.
- A retried transition, such as retire or restore, whose `If-Match` names the version just before its own transition answers the current state with the current `ETag`, not `412`.
- `version` never appears in a request body. It is `readOnly` in the representations.

## 6. Idempotency

AIP-155 (request identification), with the `Idempotency-Key` header in place of a `request_id` field.

- Every `POST` accepts `Idempotency-Key`. A repeated key replays the original response.

## 7. Errors

Replaces AIP-193 on purpose: errors are RFC 9457 problems.

- Every error is RFC 9457, `application/problem+json`:
  - `type`: `/api/v1/problems/<code-with-hyphens>`;
  - `title`: a fixed English sentence per type;
  - `status`;
  - `detail`: localized;
  - `code`: the stable code, as an extension member.
- A validation error adds `errors: [{pointer, detail}]`. `pointer` is a JSON Pointer into the body, or the name of the query parameter.
- Codes live in a registry. Each domain registers its own codes. The shared API layer imports no domain.

## 8. The resource template

One generic `Resource` class serves every resource. The reference implementation is arcorbis/budget#2012 (Django Ninja).

- **Routes.** An enum `Route`: `LIST`, `READ`, `CREATE`, `UPDATE`, `DELETE`, `SEARCH` (the `QUERY` method). A resource sets `serves = frozenset({...})`; every route not listed is off.
- **Declarations.** A resource declares its collection, tag, name, plural, model, `lookup_field` (default `public_id`), ordering, the code of its 404, the schemas of read, detail, list, create, update, delete and search, its filters and query schemas, and one tuple of error codes per route.
- **Hooks.** They take the tenant (the ledger), never the request, call the core service and hold no HTTP code:
  - `queryset(ledger)`, `filter_queryset(qs, filters)`, `list_objects(ledger, query)`;
  - `get_object(ledger, lookup, query)` returns the object or `None`; the class turns `None` into the declared 404;
  - `create_object(ledger, body, idempotency_key)` returns `Created(obj, status_code, replay)`;
  - `update_object(ledger, lookup, body, if_match)` receives the parsed `EntityTags`; `delete_object(ledger, lookup, if_match, query)` receives them and the query parsed from an optional `delete_query` schema; `search_objects(ledger, body)`;
  - `represent(obj)` and `represent_detail(obj)`.
- **Actions.** `@action(detail=True|False, response=..., method="POST", body=None, query=None, errors=(), operation_id=None, name=None, status=200, conditional=False)` declares a custom action. With `conditional=True` the action requires `If-Match` and receives the `EntityTags` as its last argument. An action without a body, such as `restore`, declares none. The default operation id is the verb in camelCase plus the resource name on one item, or its plural on the collection. The colon keeps `/<collection>:<verb>` apart from `/<collection>/{id}`, so a verb is never read as an id.
- **Singletons.** A resource with no id, or with a computed id such as a period, stays a plain route outside the class.

## 9. Contract

- The OpenAPI contract is generated from the routes, versioned in the repository, and checked for drift before every release.
- Tests validate every response against the contract, errors included.
- Response headers (`ETag`, `Location`, the `304` answer) are declared in the contract by one helper, for example `declare_headers` and `declare_not_modified`. The contract test asserts that every declared header is sent.
- Money is a decimal string plus an ISO 4217 currency code (`MoneyText`), as AIP-143 requires standard codes. Never cents, never a float.

## 10. Data access

- Every read is scoped to the ledger or the tenant of the caller. An id of another ledger or tenant answers `404`, never `403`.
- No N+1 query: tests count the queries of each endpoint.
- Every dataclass sets `slots=True`.

## 11. Field names, times and standard codes

AIP-140 (field names), AIP-142 (time and duration), AIP-143 (standardized codes).

- Field names are `lower_snake_case`, in English, without abbreviations; a boolean has no `is_` prefix.
- A timestamp is an RFC 3339 string in UTC (`2026-12-08T14:30:00Z`); its name ends with `_time`.
- A calendar date with no time is an ISO 8601 date (`2026-12-08`); its name ends with `_date`.
- Standard codes: ISO 4217 currency, ISO 3166-1 alpha-2 country, BCP 47 language, IANA time zone.

## 12. Standard fields

AIP-148.

- Every resource carries `create_time` and `update_time`, both output only.
- A soft-deleted resource carries `delete_time`, output only, set by `DELETE` and cleared by `:restore`. `delete_time` alone carries the state: no boolean such as `retired` or `deleted` stands beside it.
- `display_name` is the human-readable name when a resource has one.
- `version` (section 5) stands in for the `etag` field of AIP-148.

## 13. Partial update

AIP-134, with JSON Merge Patch in place of a field mask.

- `PATCH` takes `application/merge-patch+json` (RFC 7396): a member present replaces the field, `null` clears it, an absent member stays unchanged.
- An output-only or immutable field in the body answers `400` with a pointer to it.

## 14. Field behavior

AIP-203.

- Each field states its behavior in the contract: output only (`readOnly`), required (`required`), immutable (`x-immutable`, settable at create only), optional.
- A required field missing at create answers `400`; an immutable field changed later answers `400`.

## 15. Validate only

AIP-163.

- A create, an update or a custom action that changes data accepts `validate_only=true` as a query parameter.
- It answers what the real request would answer, changes nothing, starts no operation and stores no idempotency key.

## 16. Batch methods

AIP-231 to AIP-235.

- `GET /<collection>:batchGet?ids=…` reads several items in one request.
- `POST /<collection>:batchCreate`, `:batchUpdate` and `:batchDelete` take a list of requests.
- A batch is atomic: every item succeeds, or none changes and the answer is the first problem.
- A batch that can take long answers `202` with an operation (section 3).

## 17. Revisions

AIP-162.

- A resource whose history matters lists its revisions with `GET /<collection>/{id}:listRevisions`, paged like a collection.
- A revision is read only; it carries its own `revision_id` and `revision_create_time`.

## 18. Versions and compatibility

AIP-180 (backwards compatibility), AIP-185 (API versioning).

- The major version is in the path: `/api/v1`. It changes only for a breaking change.
- Within a major version, a change only adds: a new optional field, a new resource, a new method, a new error code. Removing or renaming a field, tightening a validation or changing a default is breaking.
- The drift check of section 9 fails on a breaking change within the same major version.

## 19. Domains

An owner decision of 2026-12-24. No AIP says where computed figures go, nor how one API is split into domains. AIP-124 (resource association) gives the first rule.

- A resource has one home, and one address. A second address for the same rows is a defect: a field or a filter replaces it.
- A path starts with the domain the resource is about, in the words of the business, never with the screen that shows it: `/api/v1/pay/employers`.
- A resource several domains use, or that covers several, is in the common part: `/api/v1/common/categories`.
- `/api/v1/administration` holds what administers the system itself: its accounts and its own settings. A list a person picks from stays with its domain, even when only an administrator changes it. Rights are declared on a resource, never deduced from its address.
- What the application computes is under `metrics` in its domain, read only: `/api/v1/pay/metrics/months`. A figure drawn from several domains is under the metrics of the common part. The figures of one item are under that item: `/api/v1/brokerage/accounts/{id}/performance`.
- A resource with exactly one instance under its parent has no id, no create and no delete (AIP-156): `/api/v1/common/account/preferences`. One whose fields are all output only has no update.

## 20. Enumerations and states

AIP-126 (enumerations), AIP-216 (states). Departs on purpose from their upper case: a value is `lower_snake_case`, as a field name is.

- A closed set of values is an enumeration in the contract. A set that changes often is a string, with its values documented.
- A standard code (section 11) is never replaced by an enumeration.
- A client accepts a value it does not know: adding one is compatible (section 18).
- The state of a resource is one output-only field, `status` or a name that ends with `_status`. An action changes it (section 2), never a create or an update.
- A state that lasts is an adjective (`active`), one that is over a past participle (`succeeded`), one under way an `-ing` form (`running`).

## 21. Lists, ranges and quantities

AIP-144 (repeated fields), AIP-145 (ranges), AIP-141 (quantities).

- A list has a plural name and a documented bound. It holds the ids of other resources, never their bodies.
- A range of times excludes its end: `start_time`, `end_time`. A range of dates that includes its last day says so: `first_date`, `last_date`. The contract states which one a range is.
- A quantity names its unit in its last word: `duration_seconds`. Money and ratios have their own types (section 9).
- A count ends with `_count`.

## 22. Values nobody knows

AIP-149 (unset field values), AIP-129 (server-modified values).

- A value the application does not know is `null`, never zero, an empty text or a guess. The contract declares the field nullable and says when it is null.
- A field a client sets comes back as it was sent. A value the server chose in its place is another field, output only, prefixed with `effective_`.

## 23. Secrets

AIP-147 (sensitive fields).

- A secret is write only (`writeOnly`): no answer, no revision, no error and no log carries it.
- A resource that may hold a secret states whether it does, in an output-only boolean that ends with `_set`: `credential_set`.
- What expires carries `expire_time` (AIP-214).

## 24. Access and retries

AIP-211 (authorization checks), AIP-194 (automatic retry).

- Access is checked before the request is validated: a refused caller learns nothing about the body or the row.
- A client repeats by itself a safe request, or a `POST` with its `Idempotency-Key`, and only after `503` or a lost connection. `503` carries `Retry-After` when the delay is known.
- No other error is repeated unchanged.

## Review list

For each endpoint, check: the path without a trailing slash and the verb after a colon (1, 2), a soft `DELETE` with `:restore` on a resource with a history and a `204` hard `DELETE` only on a disposable one (1), the status codes (1, 3, 5), the `QUERY` body, its declared fields and its `400` (4), `version_field`, `ETag`, `If-Match` with `428` before `404`, `412`, `304` and a read-only `version` (5), `Idempotency-Key` on `POST` (6), the problem types and their registry (7), `serves`, the declared error codes per route and hooks without HTTP code (8), the contract and its drift check (9), scoping, query counts and `slots=True` (10), field names, times and codes (11), standard fields (12), merge patch (13), field behavior in the contract (14), `validate_only` (15), batches (16), revisions (17), the compatibility of the change (18), one home in the right domain (19), enumerations and output-only states (20), names of lists, ranges and quantities (21), `null` where nothing is known (22), write-only secrets (23), and access checked first (24).
