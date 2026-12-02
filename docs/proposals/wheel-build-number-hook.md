# A hook for the numeric wheel build tag

- Author: Shanmukh Pawan
- Created: 2026-12-02
- Status: Proposed

## What

This enhancement proposes a new configurable hook, `wheels.build_number_hook`.
The hook supplies the numeric part of the build tag for a wheel built from
source. If a project does not configure the hook, Fromager uses the changelog.

## Why

Fromager counts the changelog entries for the package version and the active
variant. A project can keep a list of package versions to build and record the
build number next to each version.

For example, a project fixes a patch for `example-pkg`. It updates the build
number next to version `1.2.0` in the list.

```diff
- "1.2.0": 1
+ "1.2.0": 2
```

The hook would return `2` for `example-pkg` version `1.2.0`. With no suffix,
Fromager would name the wheel `example_pkg-1.2.0-2-py3-none-any.whl`.
Each project chooses how its hook gets the build number.

## How

The global `settings.yaml` names one importable callable. This follows the
configuration pattern of the [wheel build tag suffix hook](wheel-build-tag-hook.md).

```yaml
wheels:
  build_number_hook: "myproject.hooks:build_number_hook"
```

### Hook contract

```python
from packaging.version import Version


def build_number_hook(
    *, name: str, version: Version, variant: str, default_number: int
) -> int: ...
```

- `name` is the normalized package name.
- `version` is the resolved public version, with any local version label removed.
- `variant` is the active Fromager variant.
- `default_number` is the changelog count for the package version and active
  variant. The count is zero when there are no entries.

The hook returns a nonnegative integer. It must return the same build number
for the same inputs and configuration. The hook must work before a wheel exists.

Fromager uses the build number to stamp source wheels. It also uses the build
number to compute the expected tag for cache lookup, including bootstrap's
local filename search. The existing suffix hook supplies any suffix. Each
cache path applies its current matching rules.

Fromager keeps the publisher's build tag on prebuilt wheels.
