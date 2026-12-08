---
name: api-design
description: 'The HTTP API rules of the arcorbis repositories (owner decisions, 2026-12-08). Use before designing, implementing, reviewing or testing an HTTP API: an endpoint, a route, a resource, a custom action, a long-running operation, search and pagination, ETag and If-Match, Idempotency-Key, error responses, the OpenAPI contract, money fields, or the data access behind an endpoint.'
---
# api-design

These rules bind every HTTP API of the organization. A design or a review checks each section. A rule that does not fit is a question to the owner, never a silent exception.

## 1. Resources and verbs

- Collections are plural nouns under `/api/v1`. No path ends with a slash: `/api/v1/accounts`, never `/api/v1/accounts/`.
- `GET /<collection>` lists, paged. `QUERY /<collection>` searches (section 4). `POST /<collection>` creates and answers `201` with `Location` and `ETag`. `Location` is built by reverse resolution from a URL name per collection, never hard-coded. An idempotent replay answers the `ETag` of the stored snapshot.
- `GET /<collection>/{id}` reads one item. `PATCH` updates it partially. `DELETE` is a soft delete: the retired row stays in the history.
- A hard delete exists only in the admin, never in the API.
- There is no `PUT`.
- Public ids are opaque. A database primary key never appears in a path or a body.

## 2. Custom actions

- A verb that is not create, read, update or delete is a custom action, sent with `POST`, its verb after a colon (AIP-136):
  - on one item: `POST /<collection>/{id}:<verb>`, for example `POST /accounts/{id}:restore`;
  - on the collection: `POST /<collection>:<verb>`, for example `POST /transactions:import`.
- A verb is never a path segment: `/<collection>/{id}/<verb>` and `/<collection>/<verb>` are not used.
- Examples: `import`, `synchronize`, `restore`, `confirm`, `undo`. HTTP has no undelete verb: restoring a soft-deleted item is the action `restore`.
- References: Google AIP-136 (custom methods) and AIP-164 (soft delete).

## 3. Long operations

- An action that finishes at once answers `200`.
- A long action answers `202 Accepted` with `Location: /api/v1/operations/{id}`.
- `GET /api/v1/operations/{id}` returns `status` (`pending`, `running`, `succeeded` or `failed`), and a `result` link or a `problem`.
- A second start while the same operation runs answers that running operation instead of starting another.
- Reference: Google AIP-151.

## 4. Search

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
- The contract uses the OpenAPI 3.2 `query` operation, or an `x-` extension while the tooling lacks 3.2.
- Every proxy on the path must pass the `QUERY` method; a deployment checks it.

## 5. Concurrency

HTTP conditional requests (RFC 9110). The reference implementation is arcorbis/budget#2014.

- A resource declares `version_field`. When it is set, every answer that carries one item sends a strong `ETag: "<version>"`: `GET`, the `201` of a create, `PATCH`, and conditional actions.
- `PATCH`, `DELETE` and conditional actions require `If-Match`:
  - a missing `If-Match` answers `428` `precondition_required`, checked before the `404`;
  - `If-Match` uses strong comparison and accepts a list of tags; a mismatch, a weak tag, `*` or unparseable text answers `412` `precondition_failed`.
- `If-None-Match` on `GET` uses weak comparison; a match, or `*` when the item exists, answers `304`.
- A retried transition, such as retire or restore, whose `If-Match` names the version just before its own transition answers the current state with the current `ETag`, not `412`.
- `version` never appears in a request body. It is `readOnly` in the representations.

## 6. Idempotency

- Every `POST` accepts `Idempotency-Key`. A repeated key replays the original response.

## 7. Errors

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
  - `update_object(ledger, lookup, body, if_match)` and `delete_object(ledger, lookup, if_match)` receive the parsed `EntityTags`; `search_objects(ledger, body)`;
  - `represent(obj)` and `represent_detail(obj)`.
- **Actions.** `@action(detail=True|False, response=..., method="POST", body=None, query=None, errors=(), operation_id=None, name=None, status=200, conditional=False)` declares a custom action. With `conditional=True` the action requires `If-Match` and receives the `EntityTags` as its last argument. An action without a body, such as `restore`, declares none. The default operation id is the verb in camelCase plus the resource name on one item, or its plural on the collection. The colon keeps `/<collection>:<verb>` apart from `/<collection>/{id}`, so a verb is never read as an id.
- **Singletons.** A resource with no id, or with a computed id such as a period, stays a plain route outside the class.

## 9. Contract

- The OpenAPI contract is generated from the routes, versioned in the repository, and checked for drift before every release.
- Tests validate every response against the contract, errors included.
- Response headers (`ETag`, `Location`, the `304` answer) are declared in the contract by one helper, for example `declare_headers` and `declare_not_modified`. The contract test asserts that every declared header is sent.
- Money is a decimal string plus an ISO 4217 currency code (`MoneyText`). Never cents, never a float.

## 10. Data access

- Every read is scoped to the ledger or the tenant of the caller. An id of another ledger or tenant answers `404`, never `403`.
- No N+1 query: tests count the queries of each endpoint.
- Every dataclass sets `slots=True`.

## Review list

For each endpoint, check: the path without a trailing slash and the verb after a colon (1, 2), the status codes (1, 3, 5), the `QUERY` body, its declared fields and its `400` (4), `version_field`, `ETag`, `If-Match` with `428` before `404`, `412`, `304` and a read-only `version` (5), `Idempotency-Key` on `POST` (6), the problem types and their registry (7), `serves`, the declared error codes per route and hooks without HTTP code (8), the contract and its drift check (9), and scoping, query counts and `slots=True` (10).
