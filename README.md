# @typeship-ax/sdk

TypeScript SDK for the Typeship API. [API reference](./api.md)

Resolve an OpenAPI or GraphQL Spec and keep every selected CLI, MCP, and SDK Target current.

## Installation

```sh
npm install @typeship-ax/sdk
```

Requires Node.js 22+ or a modern browser or edge runtime with `fetch`, `AbortController`, and Web Streams. The package is ESM.

## Quickstart

```ts
import { Typeship } from "@typeship-ax/sdk";

const client = new Typeship({
  bearerToken: process.env["TYPESHIP_TOKEN"], // the default; can be omitted
});

const result = await client.packages.create({ type: "cli", source: { type: "url", url: { href: "https://typeship.dev/examples/petstore/openapi.yaml" } } });
console.log(result);
```

## Authentication

- **Bearer token**: `bearerToken` (a string, or a callback for tokens that expire), sent as `Authorization: Bearer <token>`.

`defaultHeaders` adds headers to every request (API version headers, tenant ids); `onRequest` can rewrite any request before it is sent.

## Request types

Each method's params have an exported type, so they can be built in a variable or a helper:

```ts
import type { PackagesCreateParams } from "@typeship-ax/sdk";

const params: PackagesCreateParams = { type: "cli", source: { type: "url", url: { href: "https://typeship.dev/examples/petstore/openapi.yaml" } } };
const result = await client.packages.create(params);
```

## Field names and dates

Fields are camelCase: a snake_case name the API sends, such as `created_at`, is `createdAt` in arguments and results, and the client converts both ways. Other names, map keys, and fields the spec does not declare pass through as the API spells them, so an extra request field or a new response field still works. `date-time` values are `Date` objects, sent back as ISO 8601 in UTC with millisecond precision; calendar dates stay strings. `response.rawBody` from `.withResponse()`, and `page.body` on a page, are the parsed JSON as the API sent it, with wire names and date strings.

## Error handling

Awaiting a call returns the response data. Failures throw typed errors.
Every HTTP error is an `ApiError`. Each status family has one class, raised whether or not the operation documents the status: `BadRequestError` (400), `UnauthorizedError` (401), `ForbiddenError` (403), `NotFoundError` (404), `ConflictError` (409), `UnprocessableEntityError` (422), `RateLimitError` (429), and `ServerError` (5xx). Parse, validation, and transport failures have distinct classes:

```ts
import { ResponseParseError, NotFoundError } from "@typeship-ax/sdk";

try {
  const result = await client.organization.get();

  console.log(result); // typed success payload
} catch (error) {
  if (error instanceof ResponseParseError) {
    console.error(error.body); // malformed successful JSON, preserved as text
  }
  if (error instanceof NotFoundError) {
    console.error(error.message, error.code); // the API's own message and code
  }
  throw error;
}

```

Every error exposes `code`, `status`, `requestId`, `body`, and an actionable `message`.

## Pagination

Await a list call for its first `Page`, or iterate it for lazy pagination. Both paths throw the typed error when a page fails:

```ts
for await (const item of client.projects.list()) {
  // every item from every page, fetched lazily
}

// or page manually:
const page = await client.projects.list();
page.items;
await page.getNextPage();
```

## Response metadata

Call `.withResponse()` on any non-paginated call for the payload together with the response's status, headers, request id, and raw body. Paginated pages expose the same metadata as `page.response`. HTTP and response-parse errors expose it on `error.response`.

```ts
const { data, response } = await client.organization.get().withResponse();
console.log(response.status, response.requestId, data);
```

## Configuration

```ts
new Typeship({
  baseUrl: "https://typeship.dev/api/v1", // default
  timeoutMs: 60_000, // per attempt
  maxRetries: 2,     // retryable failures only
  fetch: globalThis.fetch, // or your own: proxies, tests, instrumentation
});
```

Per-call overrides ride on the last argument: `{ timeoutMs, maxRetries, headers, signal }`.

For a parameter or field this SDK does not list yet, pass `extraQuery` or `extraBody` in the same argument. `client.withOptions({ timeoutMs: 120_000 })` returns a client with different defaults. `client.request({ method, path, query, body })` calls an endpoint the SDK has no method for, with the same credentials, retries, and errors.

`validate: true` checks request and response bodies against the spec's schemas at runtime, with no added dependencies.

Timeouts apply to each attempt. By default, the client makes up to two retries for `408`, `429`, `500`, `502`, `503`, and `504`; non-idempotent calls retry only on `429`, when the operation declares an idempotency key, or when explicitly enabled. `Retry-After` takes precedence over exponential backoff.

Use `onRequest`, `onResponse`, and `onError` for instrumentation. `debug` receives one structured event per attempt and never includes headers or bodies.

## Versioning

Releases follow [semantic versioning](https://semver.org/). Until 1.0.0, a minor release can change the public API, so depend on a single minor version.

Generated from the OpenAPI spec by [Typeship](https://typeship.dev).
