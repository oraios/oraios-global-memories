# Software Design

Read and apply `mem:global/oraios/oop` for object-oriented design.

Use dataclasses for simple data storage in place of dictionaries or tuples.

# Testing

The key principle is to test *only* externally observable behavior and guarantees, never implementation structure.
* Litmus test: a behaviour-preserving refactoring must not break any test. A test that could break is wrong and must not be written.
* When functionality is removed, you delete its tests. You never add tests asserting the *absence* of something;
  absence of an implementation detail is not a behaviour, and such tests only freeze the current implementation and burden maintenance.
* Fewer, behaviour-anchored tests are preferred; a missing test is better than an implementation-coupled one.

Language-server tests are pytest-marker-gated (one marker per language; see `pyproject.toml` `[tool.pytest.ini_options].markers`). Default `poe test` runs unmarked tests + whatever `PYTEST_MARKERS` selects.
Snapshot tests use syrupy.

# Docstrings & Comments

* You consistently use reStructuredText.
* You structure function implementations into functional blocks that are separated by blank lines.
  Atop each functional block, you write an elliptical phrase (starting with lower-case letter) that describes the purpose of the
  block in a concise manner.
* When describing parameters, methods/functions and classes, you use a precise style, where the initial (elliptical) phrase
  clearly defines *what* it is. Any details then follow in subsequent sentences.
* A function/class docstring starts with an upper-case letter; parameter/return docstrings start with a lower-case letter.
* Each piece of information appears exactly once, at the element that owns it: callers do not
  explain callees' internals, and callees do not describe their callers.
