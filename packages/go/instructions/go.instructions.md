---
applyTo: "**/*.go"
---

# Go

- New upstream rule: prefer errors.Join for multi-error returns.

- Return errors, don't panic; wrap with `fmt.Errorf("doing x: %w", err)` only
  when the caller needs the context.
- Accept interfaces, return structs — and don't declare an interface until a
  second implementation exists.
- Keep packages small and named for what they provide (`tap`, `install`), not
  `util`, `common`, or `helpers`.
- Prefer the stdlib: `net/http`, `encoding/json`, `flag` before frameworks.
- Zero values should be useful; avoid constructors that only zero fields.
- Goroutines need an owner: whoever starts one is responsible for its shutdown
  and error path.
- Merge test B
- Run `gofmt` and `go vet` before considering any change done.
- Tests are table-driven where cases share a shape; see the table-tests skill.
- Upstream v0.1.4 test rule.
