---
name: tdd-bdd
description: Write tests first using TDD, structured as BDD behaviors with Given/When/Then. Test names describe the behavior under a scenario, not the implementation. Use whenever adding a feature, fixing a bug, or modifying behavior in any language with a test framework (JUnit, pytest, Jest, RSpec, etc.).
---

# Test-Driven + Behavior-Driven Development

Every change starts with a failing test that describes a behavior. The test is the specification.

## TDD loop

1. **Red** — write the smallest failing test that captures the next behavior.
2. **Green** — write the simplest production code that makes it pass. No more.
3. **Refactor** — clean up production *and* test code with the safety net of green tests.

Bug fixes start the same way: reproduce the bug as a failing test, then fix.

## Test naming

A test name is a sentence describing **the expected behavior under a specific scenario**. Use the ubiquitous language of the domain.

Preferred patterns:
- `should_<expected_behavior>_when_<scenario>`
- `<scenario>_<expected_behavior>` (when underscores aren't idiomatic, use the framework's natural sentence form)

```java
@Test
void should_apply_loyalty_discount_when_customer_has_gold_status() { ... }

@Test
void should_reject_order_when_any_item_is_out_of_stock() { ... }
```

Avoid:
- `testProcessOrder1` — describes the method, not the behavior.
- `should_work` — describes nothing.
- `should_call_repository_save` — describes implementation.

## Test body: Given / When / Then

Every test has three labelled sections. Use comments (`// given`, `// when`, `// then`) or the framework's BDD syntax. Each section does one thing.

```java
@Test
void should_apply_loyalty_discount_when_customer_has_gold_status() {
    // given
    Customer customer = aCustomer().withStatus(GOLD).build();
    Order order = anOrder().forCustomer(customer).withItem("book", money(100)).build();

    // when
    Money total = order.total();

    // then
    assertThat(total).isEqualTo(money(90));
}
```

```python
def test_should_apply_loyalty_discount_when_customer_has_gold_status():
    # given
    customer = a_customer(status=GOLD)
    order = an_order(customer=customer, items=[item("book", 100)])

    # when
    total = order.total()

    # then
    assert total == Money(90)
```

```javascript
it("should apply loyalty discount when customer has gold status", () => {
  // given
  const customer = aCustomer({ status: "GOLD" });
  const order = anOrder({ customer, items: [item("book", 100)] });

  // when
  const total = order.total();

  // then
  expect(total).toEqual(Money.of(90));
});
```

## Rules

1. **No production code without a failing test first.** Walking-skeleton/spike code is the only exception, and it's deleted before merge.
2. **One behavior per test.** Multiple `then` assertions are fine if they describe one behavior; multiple `when` actions usually mean two tests.
3. **Test through the public API.** Don't reach for private methods; if a private behavior is hard to reach, the design is telling you something.
4. **Arrange via builders or factories.** `aCustomer().withStatus(GOLD).build()` reads like the domain; long inline setup obscures the scenario.
5. **Avoid mocks for value objects and pure logic.** Mock only at architectural seams (repositories, gateways, clocks).
6. **Tests are first-class code.** Same naming, same SLAP, same review bar as production.
7. **Fast, deterministic, isolated.** No sleeps, no real network, no shared mutable state between tests.
8. **Keep red short.** Don't write five tests at once — write one, make it green, refactor, then the next.

## Higher-level BDD

For acceptance / feature tests, the same Given/When/Then maps to Gherkin:

```gherkin
Feature: Loyalty discount
  Scenario: Gold customer placing an order
    Given a customer with gold status
    And an order containing a book priced at 100
    When the order total is calculated
    Then the total should be 90
```

Use this style for end-to-end specs that a non-developer can read. Unit tests stay as code with the same shape.

## Checklist before committing

- [ ] Did I see the test fail before making it pass?
- [ ] Does the test name describe a behavior in domain language?
- [ ] Are `given`, `when`, `then` clearly separated?
- [ ] Is there exactly one behavior under test?
- [ ] Does it go through the public API only?
