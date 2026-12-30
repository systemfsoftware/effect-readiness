# @systemfsoftware/effect-readiness

## 2.0.0

### Major Changes

- Require Node.js 26 or later. The package now declares `engines.node` as `>=26.0.0`, the line the workspace tests on.

## 1.1.5

### Patch Changes

- Requires `@effect/platform-node` 4.2.1 or later.

- Releases are versioned by pnpm from this version on. The published code is unchanged.

## 1.1.4

### Patch Changes

- Depends on published @systemfsoftware packages by caret range, so the package installs from npm.

  `Wait.forHttp` sends the host and port it dials as the request's `Host` header, instead of a fixed `ref`, so a server that enforces its domain (Grafana with `enforce_domain`) answers the probe instead of redirecting it.

## 1.1.3

### Patch Changes

- Requires Effect ^4.1.2.

## 1.1.2

### Patch Changes

- First release tagged from this repository and published to npm through trusted publishing.
