---
name: javadocs
description: Write JavaDocs that document the contract for callers — not restate the code. Use on public APIs, library boundaries, and non-obvious behavior. Skip on private members, trivial accessors, and self-explanatory overrides. Use when authoring or modifying Java/Kotlin/Groovy code with public types, when reviewing API surface, or when generating published documentation.
---

# JavaDocs — where they help, where they don't

A JavaDoc is a contract for the caller. It says what the method/class promises, what it requires, and how it can fail. It is **not** a paraphrase of the signature.

## When to write a JavaDoc

Write one when:

- **Public API of a library or module** — anyone outside the package may call this.
- **Contract is non-obvious** — preconditions, postconditions, side effects, ordering, idempotency, thread-safety, nullability, units.
- **Exceptions are part of the contract** — what triggers them, and what state they leave behind.
- **The behavior surprises** — performance characteristics, eventual consistency, retry behavior, blocking vs non-blocking.
- **Cross-references help** — `{@link}` to related types, `@see` to alternatives.

## When to skip

Skip when the comment would only restate the code. In particular:

- Private and package-private members where the name is self-explanatory.
- Trivial getters / setters / records / data classes.
- Obvious overrides — let `{@inheritDoc}` carry the parent's doc; only override the doc when behavior actually differs.
- `equals`, `hashCode`, `toString` unless they have noteworthy semantics.
- Test methods — the test name is the documentation.

A noisy `@param name the name` adds nothing and rots when the parameter is renamed. Delete it.

## Structure

```java
/**
 * One-sentence summary ending in a period. Active voice, present tense.
 *
 * <p>Longer description if needed. Explain WHY a caller would use this,
 * notable behaviors, and any constraints. Wrap paragraphs in {@code <p>}.
 *
 * <p>Thread-safety, nullability, and side effects go here when relevant.
 *
 * @param customerId the customer placing the order; must be a registered customer
 * @param items      non-empty; each item must be in stock at call time
 * @return the placed order with its assigned id and {@code PLACED} status
 * @throws CustomerNotFoundException if {@code customerId} is unknown
 * @throws OutOfStockException       if any item became unavailable between
 *                                   validation and persistence
 * @see #cancelOrder(OrderId)
 * @since 2.4
 */
public Order placeOrder(CustomerId customerId, List<OrderItem> items) { ... }
```

## Rules

1. **Lead with one sentence.** It becomes the summary in generated docs and IDE tooltips. End it with a period.
2. **Document the contract, not the body.** Don't say "loops over items"; say "returns the total including tax".
3. **Document exceptions you throw or propagate intentionally.** Not every `RuntimeException` — only the ones a caller should react to.
4. **Document nullability and emptiness.** "Never null", "may be empty", "returns `Optional.empty()` if not found".
5. **Document units and ranges.** `delayMillis`, `0..100`, `non-negative`, `UTC`.
6. **Document thread-safety when it matters.** "Safe for concurrent use", "not thread-safe; external synchronization required", "all methods must be called on the EDT".
7. **Use `{@code ...}` for identifiers and literals**, `{@link Type#member}` for cross-references, `<p>` between paragraphs, `<ul><li>` for lists.
8. **Keep `@param`, `@return`, `@throws` only when they add information** beyond the signature. If `@param amount the amount` adds nothing, drop it — it's better to have no `@param` than empty ones, but if you keep some, keep them all for that method (style guides often require this; follow your project's convention).
9. **`{@inheritDoc}` for overrides** unless your override changes the contract. If it does, document the difference.
10. **Update the doc when you change behavior.** A stale JavaDoc is worse than none.

## Class-level JavaDocs

Public classes get a class-level doc covering:

- Purpose in one sentence.
- Responsibilities and collaborators.
- Lifecycle (construction, mutation, disposal) if non-trivial.
- Thread-safety and immutability.
- A short usage example for non-obvious APIs.

```java
/**
 * Immutable monetary amount in a single currency.
 *
 * <p>Equality and hashing are by amount and currency. Arithmetic between
 * different currencies throws {@link CurrencyMismatchException}.
 *
 * <p>Safe to share across threads.
 *
 * <pre>{@code
 * Money price = Money.of(100, "USD");
 * Money total = price.plus(Money.of(7, "USD"));
 * }</pre>
 */
public final class Money { ... }
```

## Anti-patterns

- `/** Sets the name. */ void setName(String name)` — noise.
- `@param x the x` — noise.
- Multi-paragraph docs on private helpers — they belong on the public method that exposes the behavior.
- Documenting *how* (`/** Uses a for-loop to ... */`) instead of *what* the contract is.
- Copy-pasted JavaDocs that drift from the code.

## Checklist for a public method

- [ ] One-sentence summary that a caller can act on.
- [ ] Preconditions stated (or signature makes them impossible to violate).
- [ ] Return value described including emptiness/nullability.
- [ ] Exceptions that callers should handle are listed with their triggers.
- [ ] Thread-safety / side effects called out if relevant.
- [ ] No restatement of the signature; no description of internal mechanics.
