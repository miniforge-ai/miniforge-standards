# fix: Specify strict Python dependency depth

## Overview

Place each annotated definition one stratum above its deepest same-module callee. Independent definitions can share a stratum.

## Motivation

The previous inequality allowed a caller and its callee to share a stratum. The Python fix mode already derives separate levels from the dependency graph.

## Changes in Detail

Rule 221 defines dependency depth, names `SL008`, and shows a valid three-stratum call chain and a same-stratum violation.

## Testing Plan

The good example, with its types and exception in a separate leaf module as the component anatomy
places them, passes `mypy --strict` and the Python `stratum-lint` from stratum-lint PR 32 with no
findings. Added to that module, the invalid same-stratum definition gets `SL008`.

## Deployment Plan

Consumers receive the clarified rule when they update the standards pin.

## Related Issues/PRs

PLATFORM-4273

## Checklist

- [x] Define the same-module boundary.
- [x] Show both a valid chain and an invalid edge.
