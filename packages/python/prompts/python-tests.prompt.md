---
description: Write pytest tests for the selected Python code.
---

Write pytest tests for ${selection:the code the user names}.

- Cover the happy path, each error branch, and boundary values (empty, None,
  zero, largest sensible input).
- Plain `assert` statements; `pytest.raises` for expected exceptions;
  `@pytest.mark.parametrize` when three or more cases share a shape.
- Mock only true externals (network, clock, filesystem) — never the code under
  test.
- Name tests `test_<behavior>`, not `test_<function>_2`.
- Put the file where the project's existing tests live, matching their import
  style. Run the tests and show the result.
