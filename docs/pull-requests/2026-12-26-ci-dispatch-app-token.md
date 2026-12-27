# ci: Send standards updates with a scoped app token

## Overview

"Notify consumers" fails on every dispatch with `Parameter token or opts.auth is required`. It reads
`STANDARDS_DISPATCH_TOKEN`, a secret this repository cannot see. This change replaces that secret with a
short-lived token from the `ci-bot-write` GitHub App, whose credentials this repository already has.

## Changes in Detail

1. Each matrix job creates its own token. The token covers one consumer repository and carries only
   `contents: write`, which `repository_dispatch` requires.
2. Matrix entries hold the bare repository name, because the token action takes names without an owner.
3. The header comment describes the app in place of the personal access token.

`ci-bot-read` cannot do this job: it has `contents: read`.

## Testing Plan

1. The app has `contents: write` in the organization, and the token action accepts every input used here.
2. This workflow does not run on a pull request. The push to `main` at merge is its first test.
3. A job fails at the token step if the app is not installed on that job's repository. The other jobs still
   run, because `fail-fast` is off.

`thesium` receives the event but has no workflow that listens for it, so it still needs manual bumps.
