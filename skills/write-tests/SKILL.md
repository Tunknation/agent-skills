---
name: "write-tests"
description: "Write, review or repair automated tests in any language: black-box tests of behaviour through public interfaces, checked fakes before mocks, properties for rules that say never, test-first."
---

# Writing tests

A test states one thing the system does, in the words of the people who use it, and checks it from the outside. It fails when that behaviour breaks, and it passes through any rewrite that keeps the behaviour. If the repo has its own test rules (a test strategy, AGENTS.md, CONTRIBUTING.md), they win where they differ.

## 1. The black-box rule
A test may know three things: what was put in, what the system was asked to do, and what came out. It may not know how the result was produced.
- **The rewrite check:** if the code were rewritten from scratch with the same behaviour, would this test still compile and pass? If not, it is tied to structure.
- **The break check:** name one realistic bug that would make this test fail. If you cannot, the test protects nothing.

Knowing the code is fine for choosing which cases to test: a boundary, a branch, a mistake nothing catches. It is not fine for what the test touches or asserts.

## 2. Before writing
1. Read the repo's test strategy and a few existing tests. Reuse their builders, fakes and naming.
2. Choose the boundary: the interface a real caller uses, such as a public API, a command, or a use case with its ports. Take the widest boundary that keeps the test fast and deterministic. If the repo does not say where tests go and the choice is not obvious, ask once.
3. List the behaviours as plain sentences before any code: the normal cases, the edges, the refusals and the failures. One sentence becomes one test.
4. If the behaviour cannot be reached from outside, that is a finding about the design. Say so, and pass the dependency in. Do not reach inside.

## 3. Test first, one behaviour at a time
1. Write one test for the next behaviour.
2. Run it and see it fail because the behaviour is missing, not because of a typo. A new test that passes at once has proved nothing yet: if earlier code already covers the behaviour, break the code on purpose and see the test fail.
3. Write the simplest code that makes it pass.
4. Refactor with every test passing and no test edited.

- A new behaviour is the reason for a test. A new function or class is not.
- Do not write all the tests first and all the code after. Tests written in bulk describe imagined behaviour.
- A bug fix starts with the test that reproduces the bug.
- Before changing code that has no tests, first pin its present behaviour at the boundary.

## 4. The shape of a test
- The name states the behaviour and its outcome: "an empty account refuses a withdrawal", not "test withdraw". An "and" in the name usually means two tests.
- Given, when, then, in that order, once. Several assertions are fine when they describe one outcome.
- Straight-line code. No loops, branches or calculations in a test.
- Expected values are literals, worked out by hand or taken from the specification. Never compute them with the code under test, its helpers, or a copy of its logic.
- Every value that decides the outcome is visible in the test. Everything else is left to defaults.
- Assert what a caller can observe: what was returned, the state as read back through the interface, messages sent to other systems, reports. Not private state, and not a store read behind the interface's back.
- To claim that nothing else happened, compare the whole observable state before and after. Do not list calls that were not made.
- A failure says what was expected and what was found, in domain words.

## 5. Dependencies
Replace only what sits outside the boundary and is slow, non-deterministic or not yours: other systems, the network, the clock, randomness, and failures you need to inject. Never replace a part of the system under test.

In order of preference:
1. **The real thing**, when it is fast and deterministic.
2. **A fake:** a small working implementation, usually in memory. One suite of contract tests runs against both the fake and the real thing, so the fake cannot drift. When the real thing surprises you, add the contract test first, then correct the fake.
3. **A stub** with fixed answers. Take the answers from a recorded real response or the documentation, with every field the real one has. Never invent them.
4. **A check on the calls made:** only for a message to a system you do not own, where the message is the outcome, such as a mail sent or a payment requested. Check only the parts of it that are the contract.

- Never assert on calls between internal parts, or on their count or order.
- Never assert on the stand-in itself.
- No hooks in production code that only tests use.

## 6. The test's own language
Scenario builders and assertion helpers are the one place that knows how the system is put together. When construction changes, they change and the tests do not.
- Builders speak domain words and give a default for everything a test does not care about.
- An assertion helper states one fact in domain words.
- No shared fixture that tests quietly depend on.
- Keep them small. A builder with logic of its own needs its own tests.

## 7. Rules that say "never" or "always"
Examples cannot carry a rule that must hold for every input. Where breaking the rule would be serious, write it as a property with generated input, using the repo's property-testing library. If the repo has none, say so and propose one. Do not add a dependency or write a generator by hand unasked.
- Useful kinds, strongest first: agree with a simple model, relate two runs (twice is the same as once, order makes no difference, adding one thing never removes another), hold an invariant after any sequence of operations, survive a round trip.
- Generate what an unlucky or hostile world would: empty, huge, repeated, malformed, reordered, interrupted at any step.
- Do not restate the implementation as the property.
- Keep each failing case, once fixed, as a named example test.

## 8. What every test keeps
- **Deterministic:** a controlled clock, seeded randomness, no real network, no sleeping.
- **Independent:** of other tests and of the order they run in.
- **Fast:** enough to run on every change.
- **Specific:** a failure points at the cause.

## 9. Changing and failing tests
- Only a change in behaviour changes a test. A refactoring that breaks a test has found a faulty test. Remove the coupling. Do not adjust the assertion.
- A failing test is information. Never make it pass by weakening an assertion, loosening a match, skipping, disabling or deleting it. Fix the code. If the behaviour was changed on purpose, change the test and say so.
- A test that fails only sometimes is broken. Find the input that is not controlled.
- Before handing over, the whole suite passes. Report any failure, including one you did not cause.

## 10. Check the tests
Before handing over, break the code on purpose, in your head or with a mutation testing tool: a flipped condition, a boundary moved by one, a missing side effect, an empty result, a skipped validation. Each should fail a test. One that survives is a missing test, or a test that cannot fail.

## 11. Review checklist
Send a test back when it:
- breaks under a refactoring that keeps behaviour, or refers to private items,
- replaces an internal part, or asserts calls, counts or order between internal parts,
- computes its expected value the way the code does,
- is named after a function, or covers several behaviours,
- can fail only by crashing,
- depends on time, order, the network or another test,
- uses a stand-in whose behaviour nobody checked against the real thing,
- was skipped, loosened or deleted to get a passing run.

Send a change back when it alters behaviour and brings no test that fails without it.
