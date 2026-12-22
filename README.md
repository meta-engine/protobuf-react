# MetaEngine Protobuf React

<!-- metaengine:distribution -->
[Package guide](https://www.metaengine.eu/packages/protobuf-react) · [npm](https://www.npmjs.com/package/@metaengine/protobuf-react) · [NuGet engine](https://www.nuget.org/packages/MetaEngine.TypeScript.Protobuf.React)

## Pinned MetaEngine CLI

For `protobuf/react` on linux-arm64, linux-x64, osx-arm64, osx-x64, win-x64, install the MetaEngine CLI into your project. Commit the npm lockfile with the generator configuration.

```sh
npm install --save-dev --save-exact @metaengine/cli@0.1.1
```

Use the repository-local `./node_modules/.bin/metaengine` command.
<!-- /metaengine:distribution -->

[![npm version](https://img.shields.io/npm/v/@metaengine/protobuf-react.svg)](https://www.npmjs.com/package/@metaengine/protobuf-react)
[![npm downloads](https://img.shields.io/npm/dm/@metaengine/protobuf-react.svg)](https://www.npmjs.com/package/@metaengine/protobuf-react)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**Generate React TypeScript hooks and models from Protobuf definitions.**

gRPC/Connect transport over the native Fetch API, with optional TanStack Query (`useQuery`/`useMutation`) hooks and gRPC-native error handling — generated straight from your `.proto` sources.

---

## Quick Links

- **NPM Package**: [@metaengine/protobuf-react](https://www.npmjs.com/package/@metaengine/protobuf-react)
- **NuGet Package**: [MetaEngine.TypeScript.Protobuf.React](https://www.nuget.org/packages/MetaEngine.TypeScript.Protobuf.React)
- **Website**: [metaengine.eu/packages/protobuf-react](https://www.metaengine.eu/packages/protobuf-react)

---

## Features

- ✅ **React 18+** — generated API functions plus optional hooks
- ✅ **TanStack Query** — `useQuery`/`useMutation` hooks with `--tanstack-query`
- ✅ **gRPC/Connect transport** — services, messages, and enums generated straight from `.proto`
- ✅ **Native Fetch API** — zero runtime dependencies in the generated client
- ✅ **gRPC-native error handling** — a status-code taxonomy (`NOT_FOUND`, `UNAVAILABLE`, …) instead of HTTP-status guessing
- ✅ **Production-ready** — Bearer/Basic auth, timeouts, custom headers, middleware, all via CLI flags
- ✅ **TypeScript** — fully typed clients and models
- ✅ **Tree-shakeable** — separate file per model and per service

---

## Upgrading to 2.0.0

Regenerate clients, codecs and models together. Check singleton members for `undefined` before using their value. Use a Connect server and supply a duplex-capable transport for bidirectional calls.

[Release notes](CHANGELOG.md)

## Installation

```bash
npm install --save-dev @metaengine/protobuf-react
```

Or use directly with npx:

```bash
npx @metaengine/protobuf-react <input> <output>
```

---

## Requirements

- Node.js 18.0 or later
- .NET 8.0 or later runtime ([Download](https://dotnet.microsoft.com/download))
- React 18+ (and `@tanstack/react-query` if you use `--tanstack-query`)

---

## Quick Start

### Basic

```bash
npx @metaengine/protobuf-react service.proto ./src/api \
  --documentation \
  --tanstack-query
```

### Production setup

```bash
npx @metaengine/protobuf-react service.proto ./src/api \
  --tanstack-query \
  --bearer-auth API_TOKEN \
  --timeout 30 \
  --error-handling
```

### With npm scripts

Add to your `package.json`:

```json
{
  "scripts": {
    "generate:api": "metaengine-protobuf-react service.proto ./src/api --tanstack-query --error-handling"
  }
}
```

Then run:
```bash
npm run generate:api
```

### Runtime-specific examples

**Vite**:
```bash
npx @metaengine/protobuf-react service.proto ./src/api --base-url-env VITE_API_URL
```

**Next.js**:
```bash
npx @metaengine/protobuf-react service.proto ./src/api --base-url-env NEXT_PUBLIC_API_URL
```

**Create React App**:
```bash
npx @metaengine/protobuf-react service.proto ./src/api --base-url-env REACT_APP_API_BASE_URL
```

---

## CLI Options

| Option | Description | Default |
|--------|-------------|---------|
| `--base-url-env <name>` | Environment variable name for base URL | `REACT_APP_API_BASE_URL` |
| `--service-suffix <suffix>` | Service naming suffix | `Api` |
| `--options-threshold <n>` | Parameter count for options object | `4` |
| `--documentation` | Generate JSDoc comments | `false` |
| `--tanstack-query` | Generate TanStack Query hooks (`useQuery`/`useMutation`) | `false` |
| `--middleware` | Emit fetch middleware infrastructure | `false` |
| `--error-handling` | gRPC-native error handling keyed on gRPC status codes | `false` |
| `--bearer-auth <env-var-name>` | Bearer token from env var; adds `Authorization: Bearer` to all requests | - |
| `--basic-auth <userEnv:passEnv>` | Basic auth from two env vars | - |
| `--timeout <seconds>` | Per-request timeout via `AbortSignal.timeout` | - |
| `--custom-header <header=envVarName>` | Static header from env var. Repeatable. | - |
| `--date-transformation` | Convert `google.protobuf.Timestamp` response fields to `Date` objects | `false` |
| `--types-barrel` | Emit an `index.ts` barrel per folder plus a root `index.ts` | `false` |
| `--clean` | Clean output directory (remove files not in generation) | `false` |
| `--verbose` | Enable verbose logging | `false` |
| `--type-mapping <name=target>` | Override the TS type for a protobuf type. Repeatable. See [Type mapping overrides](#type-mapping-overrides) | - |
| `--help, -h` | Show help message | - |

---

## Generated Code Structure

```
output/
  ├── types/                        # One file per message/enum
  │   ├── entity.ts                 # export interface Entity { ... }
  │   ├── create-entity-request.ts
  │   └── ...
  ├── api/                          # One file per proto service
  │   ├── entity.api.ts             # EntityApi functions (+ hooks with --tanstack-query)
  │   └── ...
  ├── client.ts                     # ClientConfig, createClient, auth/headers/timeout
  └── errors.ts                     # error helpers
```

With `--error-handling`, two extra types are emitted: `types/grpc-status-code.ts` and `types/grpc-error.ts`.

---

## Features in depth

### TanStack Query hooks

```bash
npx @metaengine/protobuf-react service.proto ./src/api --tanstack-query
```

Generates `useQuery`/`useMutation` hooks in the `api/` files alongside the plain API functions. Requires `@tanstack/react-query` in your project.

### Bearer authentication

```bash
npx @metaengine/protobuf-react service.proto ./src/api --bearer-auth API_TOKEN
```

The client reads the token from `process.env.API_TOKEN` (or an explicit config value / async token provider) and adds `Authorization: Bearer <token>` to every request.

### Basic authentication

```bash
npx @metaengine/protobuf-react service.proto ./src/api --basic-auth API_USER:API_PASS
```

Reads the username and password from the two named environment variables and sends `Authorization: Basic <base64(user:password)>`.

### Timeout

```bash
npx @metaengine/protobuf-react service.proto ./src/api --timeout 30
```

Uses `AbortSignal.timeout(seconds * 1000)` and composes correctly with consumer-supplied `AbortSignal`.

### Custom headers from env vars

```bash
npx @metaengine/protobuf-react service.proto ./src/api \
  --custom-header X-Tenant-ID=TENANT_ID \
  --custom-header X-App-Id=APP_ID
```

Repeatable. Each header value is read from a separate env var.

### gRPC-native error handling

```bash
npx @metaengine/protobuf-react service.proto ./src/api --error-handling
```

Emits a `GrpcError` type and a `GrpcStatusCode` taxonomy. Errors are classified by gRPC status code rather than HTTP status: `NOT_FOUND` / `PERMISSION_DENIED` return `null`; `INVALID_ARGUMENT` / `ALREADY_EXISTS` / `FAILED_PRECONDITION` return the error body; `UNAUTHENTICATED` / `INTERNAL` / `UNAVAILABLE` throw.

### Middleware

```bash
npx @metaengine/protobuf-react service.proto ./src/api --middleware
```

Emits fetch middleware infrastructure (`Middleware` type + `chainMiddleware` + `createFetchWithMiddleware`) to compose cross-cutting behavior around the request pipeline.

---

## Type mapping overrides

Use `--type-mapping` to override the TS type emitted for a protobuf type, keyed by its **fully-qualified name**. Repeatable. Unsupported targets are hard errors.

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

---

## See it live

Try the generator with your own spec at <https://www.metaengine.eu/converters>.

---

## Programmatic Usage

The NuGet package allows programmatic use in .NET projects. See the [website documentation](https://www.metaengine.eu/packages/protobuf-react) for full C# API reference.

---

## Support

- **Issues**: [GitHub Issues](https://github.com/meta-engine/protobuf-react/issues)
- **Email**: info@metaengine.eu
- **Website**: [metaengine.eu](https://www.metaengine.eu)

---

## License

MIT License - see [LICENSE](./LICENSE) file for details.

---

## About This Repository

This is the **documentation and issue tracking repository** for MetaEngine Protobuf React. The compiled NPM package is available at [@metaengine/protobuf-react](https://www.npmjs.com/package/@metaengine/protobuf-react).

Source code is proprietary, but the package is free to use under MIT license.
