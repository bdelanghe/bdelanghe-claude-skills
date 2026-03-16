---
name: ruby-test-discipline
description: Enforce Ruby test coverage rules when editing Ruby code. For every touched file, ensure a corresponding test file exists. For every touched method, ensure one primary test named test_{method}. Use assert_* helpers for assertions and builders from test/support/builders without including them.
---

# Ruby Test Discipline

## Purpose

Use this skill whenever modifying Ruby application code or reviewing a Ruby diff.

The goal is to keep tests structurally aligned with code changes using a strict, predictable convention.

## Core Rules

### 1. Test file parity

For every Ruby file touched, ensure there is a corresponding test file.

Examples:

- `app/models/order.rb` -> `test/models/order_test.rb`
- `app/services/order_sync.rb` -> `test/services/order_sync_test.rb`
- `lib/foo/bar.rb` -> `test/lib/foo/bar_test.rb`

If the test file does not exist, create it.

### 2. One touched method, one primary test

For every method touched, there must be one primary direct test with this naming pattern:

- `test_{method}`

Examples:

- method `calculate_total` -> `test_calculate_total`
- method `sync!` -> `test_sync_bang`
- method `valid?` -> `test_valid_predicate`

When a Ruby method name contains punctuation, normalize as follows:
- `!` -> `_bang`
- `?` -> `_predicate`
- `=` -> `_setter`

If the existing suite already uses a different punctuation convention, match that convention instead.

Do not create multiple peer tests for the same touched method unless explicitly required by the user or existing suite structure.

If a method has multiple branches or cases, keep them under the same primary `test_{method}` and use helpers/builders to keep the test readable.

### 3. Assertions should be helpers

Assertions should be wrapped in helper methods named like:

- `assert_total_matches`
- `assert_invalid_order`
- `assert_sync_payload`
- `assert_creates_invoice`

Prefer domain-specific assertion helpers over repeated inline assertions.

Keep assertion helpers in the test file unless they are broadly reusable across multiple test files.

### 4. Builders live in `test/support/builders`

Any builders or setup objects should live under:

- `test/support/builders/`

Examples:

- `test/support/builders/order_builder.rb`
- `test/support/builders/customer_builder.rb`

Builders should be required, but not included.

Use them with explicit namespacing:

- `OrderBuilder.build_order`
- `CustomerBuilder.build_customer`

Do not use `include OrderBuilder`.

### 5. Require support files, do not include builders

If the project has a central test helper, require builder files there.
Otherwise require needed builders directly from the test file.

Preferred usage:

```ruby
require "test_helper"
require "support/builders/order_builder"
```

Then call:

```ruby
order = OrderBuilder.build_order
```

### 6. Keep tests aligned to touched surface area

When editing code:
- verify the corresponding test file exists
- verify each touched method has one primary direct `test_{method}` exists
- add or update assertion helpers as needed
- add builders only when setup would otherwise become noisy or repetitive

Do not add speculative tests for untouched methods unless needed for correctness.

## Running Tests

All tests should be run inside containers. Never use `ruby -Itest` directly.

For quieter output, use:

```bash
export AI_TEST_MODE=1
```

Or pass it directly to the container run command.

### Run a single test file

```bash
docker compose run --rm public bash -c 'rails test <path_to_test.rb>'
```

### Run a single test method in a file

```bash
docker compose run --rm public bash -c 'rails test <path_to_test.rb> -n <name_of_test_method>'
```

### Run with quieter output

```bash
docker compose run --rm -e AI_TEST_MODE=1 public bash -c 'rails test <path_to_test.rb>'

docker compose run --rm -e AI_TEST_MODE=1 public bash -c 'rails test <path_to_test.rb> -n <name_of_test_method>'
```

Default to the narrowest meaningful containerized test run that validates the change.

## Workflow

When editing Ruby code:

1. Identify every Ruby file touched.
2. Map each touched file to its corresponding test file.
3. Create missing test files.
4. Identify every method touched in the diff.
5. Ensure one primary direct test exists for each touched method: `test_{method}`
6. Refactor repeated assertions into `assert_*` helpers.
7. Move repeated setup into builders under `test/support/builders/`.
8. Require builders, but do not include them.
9. Run the narrowest relevant test in the container.
10. If failures indicate shared breakage, expand test scope using containerized `rails test` commands.

## Conventions

### Preferred test structure

```ruby
require "test_helper"
require "support/builders/order_builder"
require "support/builders/line_item_builder"

class OrderTest < ActiveSupport::TestCase
  def test_calculate_total
    order = OrderBuilder.build_order(
      line_items: [LineItemBuilder.build_line_item(price_cents: 500)]
    )

    total = order.calculate_total

    assert_total_cents(total, 500)
  end

  private

  def assert_total_cents(actual, expected)
    assert_equal expected, actual
  end
end
```

### Builder structure

```ruby
class OrderBuilder
  def self.build_order(**attrs)
    defaults = {
      status: "pending",
      line_items: []
    }

    Order.new(defaults.merge(attrs))
  end
end
```

## What to Avoid

Do not:
- leave a touched Ruby file without a corresponding test file
- touch a method without ensuring a primary `test_{method}` exists
- create multiple peer tests for the same touched method unless explicitly needed
- scatter repeated raw assertions instead of extracting `assert_*` helpers
- place builders inside random test files when they belong in `test/support/builders/`
- include builder modules into the test namespace
- run tests outside the container
- use `ruby -Itest`

## Review Checklist

Before finishing:
- [ ] every touched file has a test file
- [ ] every touched method has one primary `test_{method}`
- [ ] repeated assertions use `assert_*` helpers
- [ ] repeated setup uses builders in `test/support/builders/`
- [ ] builders are required, not included
- [ ] relevant tests were run in the container
- [ ] `AI_TEST_MODE=1` was used when quieter output would help
