# OpenSpec Presets

[**strict-tdd**](presets/strict-tdd.yaml) adds test-driven development guidance to OpenSpec’s built-in `spec-driven` schema.

- **Planning** — Split work into independently verifiable behaviors and map tests to specification scenarios.
- **Implementation** — For each behavior or bug fix, run a failing test, make the smallest change that passes it, then refactor with the tests green. Run the full suite before finishing.

The preset guides the agent. It does not install a test runner or enforce a CI gate.

## Use in a project

From the root of an initialized OpenSpec project, run the following command with a CLI that supports `openspec preset` (tested with 2.4.1).

```sh
openspec preset add strict-tdd https://github.com/James-Lam/openspec-presets
```

Commit the updated `openspec/config.yaml` to share the pinned revision with your team. Keep project-specific test commands and constraints in that file.

New changes use the first linked preset by default. To select this one explicitly, run the following commands with your change name.

```sh
openspec new change add-search --preset strict-tdd
openspec status --change add-search
```

## Update

Run `openspec preset update https://github.com/James-Lam/openspec-presets` in the consuming project. Review and commit the new revision in `openspec/config.yaml`. Updates also affect active changes that use the preset.

See the [OpenSpec presets documentation](https://openspec.dev/docs/presets) for local development and configuration options.
