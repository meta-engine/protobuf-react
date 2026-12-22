# Changelog

All notable changes to `@metaengine/protobuf-react` will be documented in this file.

## [2.0.0]

Generated React clients preserve singleton oneof presence, encode 64-bit integers as decimal strings and reject unsafe numbers. Streams use Connect JSON envelopes and report terminal errors.

**Migration** Regenerate clients, codecs and models together. Check singleton members for `undefined` before using their value. Use a Connect server and supply a duplex-capable transport for bidirectional calls.

[Generator 2.0.0](https://www.nuget.org/packages/MetaEngine.TypeScript.Protobuf.React/2.0.0)

## [1.0.1] - 2026-12-01

Maintenance release. Updated package publishing metadata.

### Bug Fixes

- `--options-threshold` now reads its value as a decimal number. Values such as `5` were rejected, and `10` was applied as `4`.

### Changes

- The npm README links the package guide and shows how to pin the MetaEngine CLI in a project.
- The package homepage points to the package guide on metaengine.eu.

## [1.0.0] - 2026-05-28

Initial public release.

### Features

- **React + Protobuf** — services, messages, and enums generated directly from `.proto` sources
- **gRPC/Connect transport** — over the native Fetch API, no runtime dependencies in the generated client
- **TanStack Query** — opt into `useQuery`/`useMutation` hooks alongside the plain API functions
- **gRPC-native error handling** — a `GrpcStatusCode` taxonomy and `GrpcError` type, classified by gRPC status code rather than HTTP status
- **Production-ready** — Bearer/Basic auth, timeouts, custom headers from env vars, and middleware hooks, all via CLI flags
- **Tree-shakeable** — separate file per model and per service

### CLI Flags

#### Core
- `--base-url-env <name>` — environment variable name for base URL (default: `REACT_APP_API_BASE_URL`)
- `--service-suffix <suffix>` — service naming suffix (default: `Api`)
- `--options-threshold <n>` — parameter count threshold for options object (default: `4`)
- `--documentation` — generate JSDoc comments
- `--date-transformation` — convert `google.protobuf.Timestamp` response fields to `Date` objects
- `--clean` — clean output directory (remove files no longer in generation)
- `--verbose` — verbose logging

#### React-distinctive
- `--tanstack-query` — generate TanStack Query hooks (`useQuery`/`useMutation`) alongside the plain API functions. Requires `@tanstack/react-query`.

  ```bash
  npx @metaengine/protobuf-react service.proto ./src/api --tanstack-query
  ```

- `--middleware` — emit fetch middleware infrastructure (`Middleware` type + `chainMiddleware` + `createFetchWithMiddleware`)

#### Production essentials

- `--bearer-auth <env-var-name>` — Bearer token authentication; reads from `process.env.<name>` and adds `Authorization: Bearer <token>` to every request.

  ```bash
  npx @metaengine/protobuf-react service.proto ./src/api --bearer-auth API_TOKEN
  ```

- `--basic-auth <userEnv:passEnv>` — Basic authentication from two named env vars; sends `Authorization: Basic <base64(user:password)>`.

  ```bash
  npx @metaengine/protobuf-react service.proto ./src/api --basic-auth API_USER:API_PASS
  ```

- `--timeout <seconds>` — per-request timeout via `AbortSignal.timeout`.

  ```bash
  npx @metaengine/protobuf-react service.proto ./src/api --timeout 30
  ```

- `--custom-header <header=envVarName>` — static header from env var. Repeatable.

  ```bash
  npx @metaengine/protobuf-react service.proto ./src/api \
    --custom-header X-Tenant-ID=TENANT_ID \
    --custom-header X-App-Id=APP_ID
  ```

#### gRPC-distinctive
- `--error-handling` — gRPC-native error handling. Emits a `GrpcError` type and `GrpcStatusCode` taxonomy: `NOT_FOUND` / `PERMISSION_DENIED` → null, `INVALID_ARGUMENT` / `ALREADY_EXISTS` / `FAILED_PRECONDITION` → error body, `UNAUTHENTICATED` / `INTERNAL` / `UNAVAILABLE` → throw
- `--types-barrel` — emit an `index.ts` barrel per folder plus a root `index.ts` re-exporting everything

#### Type mapping
- `--type-mapping <name=target>` — opt-in override for the TypeScript type emitted for a protobuf type, keyed by its fully-qualified name. Repeatable. Targets: `string`, `number`, `Date`, `boolean`. Unsupported targets are hard errors — no silent fallbacks.

  | Target | Emitted TS type |
  |--------|-----------------|
  | `string` | `string` |
  | `number` | `number` |
  | `Date` | `Date` |
  | `boolean` | `boolean` |

  ```bash
  npx @metaengine/protobuf-react service.proto ./src/api \
    --type-mapping google.protobuf.Timestamp=string \
    --type-mapping google.protobuf.Duration=string
  ```

  > Integer scalars (including `int64` / `uint64`) map to `number` by design so request bodies survive `JSON.stringify` and parsed responses match the wire shape. A `bigint` target is therefore not offered.
