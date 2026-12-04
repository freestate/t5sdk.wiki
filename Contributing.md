# Contributing

t5sdk is source-available under the PolyForm Noncommercial License 1.0.0. Commercial use requires a separate license.

Every contribution requires the contributor licence agreement described in `CONTRIBUTING.md`.

## Contributor licence agreement

Write in your first pull request:

```text
I agree to the CLA in CONTRIBUTING.md
```

## Source headers

New source files require:

```text
SPDX-FileCopyrightText: 2026 <your name>
SPDX-License-Identifier: PolyForm-Noncommercial-1.0.0
```

Third-party code must retain its original SPDX header and be recorded in `THIRD_PARTY_NOTICES.md`.

## Run checks

```sh
. $IDF_PATH/export.sh

tools/ci/check.py
tools/ci/check.py spdx
tools/ci/check.py docs
tools/ci/check.py build --only diagnostics,hello_lvgl
```

## Hardware claims

State whether a hardware claim was verified on a real Tab5.

Before submitting, run the diagnostics app and report the result.
