# Contributing to wisp_roadrunner

How to report a bug, request a feature and submit your changes is in the
[contributing guide of arizona-framework](https://github.com/arizona-framework/.github/blob/main/CONTRIBUTING.md).
This page has what is special here.

## Setup

You need Erlang/OTP 27 or later, Gleam 1.19 or later and rebar3 (install
via [mise](https://mise.jdx.dev/) or [asdf](https://asdf-vm.com/), which
read `.tool-versions`).

```bash
git clone https://github.com/arizona-framework/wisp_roadrunner.git
cd wisp_roadrunner
gleam deps download
```

## Workflow

Run these before every commit and before pushing. CI runs the same
checks:

- `gleam format --check src test`
- `gleam build --warnings-as-errors`
- `gleam test` (the HTTP/3 tests need a curl with HTTP/3, or Docker with
  `ROADRUNNER_GLEAM_H3_CLIENT=docker`)
- `gleam docs build`
