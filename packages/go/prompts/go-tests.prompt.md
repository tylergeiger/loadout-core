---
description: Write table-driven Go tests for the selected code.
---

Write Go tests for ${selection:the code the user names}.

- Table-driven: a slice of named cases, one `t.Run(tc.name, ...)` loop. Three
  or fewer unrelated behaviors can be separate test functions instead.
- Cover the zero value, boundary inputs, and every returned error path.
- Compare with `got`/`want` and report as `t.Errorf("f(%v) = %v, want %v", ...)`.
- Use `t.TempDir()` for filesystem work and `t.Helper()` in helpers; no
  global state between tests.
- No assertion libraries unless the project already uses one.
- Place the file as `<name>_test.go` beside the code, run `go test ./...`,
  and show the result.
