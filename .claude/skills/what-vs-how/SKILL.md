---
name: what-vs-how
description: Split intent from implementation when writing or refactoring methods. Public methods read like English at a single level of abstraction; private methods explain how. Use when authoring or modifying functions, especially when a body grows past a few statements, mixes high-level domain steps with low-level mechanics, or when reviewing methods that "do too much".
---

# Split the WHAT from the HOW

Public methods state intent. Private methods carry it out. A reader skimming the public method should understand the algorithm in domain language without reading any helper.

This is the Single Level of Abstraction Principle (SLAP) and the Stepdown Rule: each method operates at one level; deeper detail lives one level down.

## Rules

1. **One level of abstraction per method.** Don't mix domain steps (`chargeCustomer`) with mechanics (`httpClient.post(...)`) in the same body.
2. **Public methods read top-to-bottom like a paragraph.** Each statement is either a domain verb or a delegation to a well-named private helper.
3. **Extract relentlessly.** If a method has more than ~5 statements, mixes levels, or needs a comment to explain a block — extract that block into a private method named after its intent.
4. **Name by intent, not mechanism.** Public/intent: `applyLoyaltyDiscount`. Private/mechanism: `multiplyBy(0.9)` is fine internally but rarely worth a method on its own.
5. **Stepdown ordering.** Inside a class, place callers above callees so a reader scrolls downward from intent to detail.
6. **Don't extract for the sake of it.** A 2-line method with no naming benefit is noise. Extract when the name adds meaning.

## Pattern

```java
// WHAT — reads like English
public Receipt processOrder(Order order) {
    validate(order);
    Money total = calculateTotal(order);
    Payment payment = chargeCustomer(order.customer(), total);
    notifyCustomer(order, payment);
    return Receipt.of(order, payment);
}

// HOW — private, one step down
private void validate(Order order) { ... }
private Money calculateTotal(Order order) { ... }
private Payment chargeCustomer(Customer customer, Money total) { ... }
private void notifyCustomer(Order order, Payment payment) { ... }
```

## Anti-patterns

- A public method with nested loops, branching, and external calls all inline.
- Helper names that describe data (`getOrderItems`) when they should describe behavior (`itemsEligibleForDiscount`).
- "Util" classes hoarding private helpers that should be private methods on the owner class.
- Comments like `// calculate total` followed by ten lines — extract instead.

## Checklist before finishing a method

- [ ] Can a non-author read the public body and explain what it does in domain terms?
- [ ] Does every statement sit at the same level of abstraction?
- [ ] Are helpers named after intent, not implementation steps?
- [ ] Are callers above callees in the file?
