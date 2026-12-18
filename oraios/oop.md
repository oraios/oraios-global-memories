# Object-oriented design

Use an idiomatic object-oriented style with Java-like encapsulation.

## Design from the caller's perspective

* Before implementing a non-trivial change, sketch the intended call site. Identify the concepts
  involved, which object should own each responsibility and what the caller needs to know.
* Question the existing decomposition. Giving an existing method a new responsibility is a
  design decision under `mem:global/oraios/agentic-xp` even when the public API stays the same.

## Responsibility and encapsulation

* Give each concern one home. Keep parts that are only correct in combination together in one
  class. Keep its helpers and constants private and expose a minimal public interface.
* Enforce invariants through construction, types and visibility. Design interfaces that prevent
  invalid states.
* Place behaviour with the object that has the knowledge to perform it. Look for missing objects
  when callers repeatedly pass the same ID, inspect another object's state to make decisions, or
  branch on the same discriminator.
* Apply the Single Level of Abstraction Principle (SLAP). Keep orchestration and low-level details
  at separate levels. Use private methods for subordinate operations and consider a separate class
  for a distinct responsibility, invariant or lifecycle.
* For non-trivial interfaces, express behaviour through explicitly typed abstractions such as
  strategies. Prefer domain objects where callers would otherwise have to interpret raw data.

## Simplicity and design review

Judge simplicity by how easily a developer can understand and safely change the behaviour.
Encapsulating a real responsibility is valuable even with one caller and no reduction in line
count. Avoid machinery justified only by hypothetical requirements.

Before finishing, review the changed call sites and declarations for misplaced responsibilities,
leaked implementation details and mixed levels of abstraction.