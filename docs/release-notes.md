# Release notes

## v2.1.1

Picks up [metablock](https://pypi.org/project/metablock/) 3.0.0. The metablock API no longer returns the `service_id` of a block, and the 2.x client cannot read a block without it, so `metablock apply` would fail. The inputs of the action are unchanged.

[Full changelog](https://github.com/quantmind/metablock-ingress/compare/v2.1.0...v2.1.1)

## v2.1.0

Brings the action up to date with version 2 of the [metablock](https://pypi.org/project/metablock/)
python client. The client now selects the organization with a header rather than
in the URL, so the action gained an `org` input: runs against an org-scoped space
fail with a `422` without it. The client version shipped by the action is pinned
from now on, so a new client release can no longer change what the action does
without a release here.

### New features

- New `org` input, forwarded to the CLI as `--org`, defaulting to the
  `METABLOCK_ORG_ID` environment variable.
- Tag-driven release workflow: pushing a `v*` tag publishes a GitHub Release
  from this file and moves the floating major tag (`v2`) to the same commit.

### Improvements and fixes

- The `metablock[cli]` install is pinned to `2.0.0` instead of tracking the
  latest release at image build time.
- The `path` input defaults to `.` instead of being passed empty.
- The readme documents the inputs the action actually accepts: the `env` input
  it advertised was removed from `action.yml` and never reinstated.

[Full changelog](https://github.com/quantmind/metablock-ingress/compare/v2.0.0...v2.1.0)
