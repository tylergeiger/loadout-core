---
name: table-tests
description: Write and refactor Go tests as table-driven tests. Use when adding Go tests or when test functions start duplicating each other.
---

# Table-driven tests

When two or more Go test functions differ only in inputs and expectations,
collapse them into one table:

```go
func TestParse(t *testing.T) {
	tests := []struct {
		name    string
		in      string
		want    string
		wantErr bool
	}{
		{"shorthand", "owner/name", "https://github.com/owner/loadout-name", false},
		{"empty", "", "", true},
	}
	for _, tc := range tests {
		t.Run(tc.name, func(t *testing.T) {
			got, err := Parse(tc.in)
			if (err != nil) != tc.wantErr {
				t.Fatalf("Parse(%q) error = %v, wantErr %v", tc.in, err, tc.wantErr)
			}
			if got != tc.want {
				t.Errorf("Parse(%q) = %q, want %q", tc.in, got, tc.want)
			}
		})
	}
}
```

Rules:

- Every case gets a `name`; it is the first field and the `t.Run` label.
- Case-specific setup goes in the struct (a func field is fine); shared setup
  stays outside the loop.
- `t.Fatalf` for preconditions, `t.Errorf` for comparisons, so one bad case
  doesn't hide the rest.
- Don't force unrelated behaviors into one table — a table with three
  `if tc.mode == ...` branches is worse than three tests.
