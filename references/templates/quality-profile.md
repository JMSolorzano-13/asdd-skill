# templates/quality-profile.md — body of `save --type quality_profile --topic quality/stack --owner architect`. ONE per project, stack level, sections per component. Presets: quality-presets.md.
```
stack: <components: python, ts-react, ...>   source: preset|inferred|user
[generic]
naming: <...> | layout: <...> | errors: <...> | tests: Test Budget | security: <...> | deps: <...>
style-tooling: format=<cmd> lint=<cmd> typecheck=<cmd> test=<cmd>
[<component>]
naming|layout|errors|types|tests|perf|security|deps: <only project choices, verifiable>
style-tooling: <cmds>
```
