---
name: api-design
description: 'The HTTP API rules of the arcorbis repositories (owner decisions, 2026-12-08). Use before designing, implementing, reviewing or testing an HTTP API: an endpoint, a route, a resource, a custom action, a long-running operation, search and pagination, ETag and If-Match, Idempotency-Key, error responses, the OpenAPI contract, money fields, or the data access behind an endpoint.'
---
# api-design

These rules bind every HTTP API of the organization. A design or a review checks each section. A rule that does not fit is a question to the owner, never a silent exception.

## 1. Resources and verbs

- Collections are plural nouns under `/api/v1/`, and every path ends with a slash.
- `GET /<collection>/` lists, paged. `QUERY /<collection>/` searches (section 4). `POST /<collection>/` creates and answers `201` with `Location` and `ETag`.
- `GET /<collection>/{id}/` reads one item. `PATCH` updates it partially. `DELETE` is a soft delete: the retired row stays in the history.
- A hard delete exists only in the admin, never in the API.
- There is no `PUT`.
- Public ids are opaque. A database primary key never appears in a path or a body.

## 2. Custom actions

- A verb that is not create, read, update or delete is a custom action, sent with `POST`:
  - on one item: `POST /<collection>/{id}/<verb>/`;
  - on the collection: `POST /<collection>/<verb>/`.
- Examples: `import`, `synchronize`, `restore`, `confirm`, `undo`. HTTP has no undelete verb: restoring a soft-deleted item is the action `restore`.
- References: Google AIP-136 (custom methods) and AIP-164 (soft delete).

## 3. Long operations

- An action that finishes at once answers `200`.
- A long action answers `202 Accepted` with `Location: /api/v1/operations/{id}/`.
- `GET /api/v1/operations/{id}/` returns `status` (`pending`, `running`, `succeeded` or `failed`), and a `result` link or a `problem`.
- A second start while the same operation runs answers that running operation instead of starting another.
- Reference: Google AIP-151.

## 4. Search

- Search uses the HTTP `QUERY` method on the collection: `QUERY /<collection>/`, with a JSON body:
  - `q`: the text search;
  - `filters`: an object of declared field filters, for example `date_after`, `amount_min` or `include_retired`;
  - `sort`: a list of declared fields, with `-` for descending;
  - `limit` and `cursor`.
- The answer has the same page shape as `GET` of the collection. The cursor carries the query.
- `GET /<collection>/` stays a plain paged listing, with no search parameter.
- The collection answers `Accept-Query: application/json`, and `Allow` lists `QUERY`.
- `QUERY` is safe and idempotent: no CSRF check, the same authentication and tenant scoping as `GET`.
- An unknown field, a bad value or an undeclared sort field answers `400` with a problem whose `errors` point into the body.
- The contract uses the OpenAPI 3.2 `query` operation, or an `x-` extension while the tooling lacks 3.2.
- Every proxy on the path must pass the `QUERY` method; a deployment checks it.

## 5. Concurrency

- HTTP conditional requests (RFC 9110). `GET` and every write answer `ETag: "<version>"`.
- `PATCH`, `DELETE` and custom actions require `If-Match`. A missing one answers `428`; a mismatch answers `412`.
- `If-None-Match` on `GET` answers `304` when the version is unchanged.
- A retry that names the version just before a transition that the same request made answers the current state, not `412`.
- The representation carries a read-only `version`.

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

- One generic `Resource` class serves every resource.
- It registers the standard routes of section 1, each one optional.
- It calls overridable hooks: `list_objects`, `get_object`, `create_object`, `update_object`, `delete_object`, `represent`. A hook calls the core service and holds no HTTP code.
- An `@action(detail=True)` or `@action(detail=False)` decorator declares a custom action on an item or on the collection.

## 9. Contract

- The OpenAPI contract is generated from the routes, versioned in the repository, and checked for drift before every release.
- Tests validate every response against the contract, errors included.
- Money is a decimal string plus an ISO 4217 currency code (`MoneyText`). Never cents, never a float.

## 10. Data access

- Every read is scoped to the ledger or the tenant of the caller. An id of another ledger or tenant answers `404`, never `403`.
- No N+1 query: tests count the queries of each endpoint.
- Every dataclass sets `slots=True`.

## Review list

For each endpoint, check: the path and verb (1, 2), the status codes (1, 3, 5), the `QUERY` body, its declared fields and its `400` (4), `ETag`, `If-Match` and `version` (5), `Idempotency-Key` on `POST` (6), the problem types and their registry (7), hooks without HTTP code (8), the contract and its drift check (9), and scoping, query counts and `slots=True` (10).
