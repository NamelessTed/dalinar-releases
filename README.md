# Dalinar releases

This repo is **not** the Dalinar project itself — it's just the signed update feed Dalinar's
own self-update checks against.

- The actual source code, README and license are at [NamelessTed/dalinar](https://github.com/NamelessTed/dalinar).
- Each file in [`releases/`](releases/) is a signed Dalinar package build; `releases/latest`
  names the current one. Dalinar's self-update fetches from here, verifies the signature, and
  offers the update — you approve it in the app before anything installs.
- Nothing here is meant to be downloaded or run by hand.
