# Typeship: agent guide

Instructions for coding agents that call the Typeship API through this TypeScript SDK (API version 1.0.0, package version 0.31.0).

Resolve an OpenAPI or GraphQL Spec and keep every selected CLI, MCP,
and SDK Target current.

Every operation outside Packages requires a bearer credential: an organization
API key from the console, or an OAuth access token carrying the operation's
read, generate, or write capability and the organization selected during
consent. OAuth grants cannot switch organizations after consent. A browser
session is not a credential for this API. The exceptions are Packages:
createPackage works anonymously with the free plan's limits, and the
token it returns reads that one Package.

Examples use Parcel, a fictional delivery service. Replace its domains,
repository names, and resource identifiers with your own. The hosted
petstore Spec is a runnable sample.

## Before writing code
- `api.md` is the method reference; `api.json` is the machine-readable contract: every operation's inputs, outputs, errors, `safety` (`read`, `write`, or `destructive`), and an example. Look up exact names there instead of guessing.
- `README.md` covers installation and setup.
- Zero runtime dependencies; everything runs on platform `fetch` (Node 22+, browsers, edge).

## Authentication
- Bearer token: `TYPESHIP_TOKEN` env var, or the `bearerToken` client option.

## Using the SDK
```ts
import { Typeship } from "@typeship-ax/sdk";
const client = new Typeship({ /* auth options above */ });
```
- Awaiting a call returns the response data or throws a typed error. Catch `ApiError` for HTTP failures, `ResponseParseError` for malformed successful JSON, or `TransportError` for connection failures.
- Paginated methods return a `PagePromise`: awaiting it returns the first `Page`; `for await (const item of client.x.list())` walks every page and throws the typed error if a page fails.
- Every method takes its path arguments, then one `params` object, also when it has none yet: the query and header parameters and the body's fields. A body that is a list, a map, a file or text is its `body` field. Pass `{}` for it to reach the request options.
- Every method takes a last `{ timeoutMs, maxRetries, headers, signal }` argument for per-call overrides, plus `extraQuery` and `extraBody` for a parameter or field the SDK does not list. `client.request({ method, path, query, body })` calls an endpoint it has no method for. Errors carry `code`, `status`, `requestId`, `body`, and an actionable message; pages carry response metadata.
- Uploads take a `Blob` (a `File` for a filename).
- Fields are camelCase: a snake_case wire name such as `created_at` is `createdAt` in arguments and results. Other names, map keys, and fields the spec does not declare stay as the API spells them. `api.md` shows TypeScript names; `api.json` shows wire names. `date-time` values are `Date`s; `(await call.withResponse()).response.rawBody` is the parsed JSON as the API sent it.
- `debug: true` (or a function) on the client logs one redacted line per request.

## Safety
- Read credentials from the environment or a secret store. Never hard-code them, print them, or put them in URLs or command arguments.
- Check an operation's `safety` and `confirmation_required` in `api.json` before calling it. Confirm with the user before running a `write` or `destructive` operation they did not ask for.
- The client already retries transient failures, honoring `Retry-After`, and retries a write only when that is safe. Do not wrap calls in another retry loop: a repeated write can apply twice.

## Documentation
- The reference for this exact package: `api.md` (offline, always current with the code).
- Conceptual guides live on the docs site, and `https://typeship.dev/docs/llms.txt` lists its pages. For questions about how the API's concepts fit together (flows, ordering, environments), fetch the index and read only the pages you need. Relative links in the spec resolve against `https://typeship.dev/docs`.
