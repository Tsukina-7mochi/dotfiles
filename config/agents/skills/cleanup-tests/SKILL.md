---
name: cleanup-tests
description: Cleanup tests
disable-model-invocation: true
---
Improving test coverage for its own sake has no meaning, and tests without a purpose become a liability. Every test must have a purpose, and redundant or excessive tests should be eliminated. For example, tests should not be written for contracts of dependent frameworks, data structure transformations simple enough, or procedures with self-explanatory behaviors.

Scan all tests, combine those that should be integrated, and delete tests not contributing to quality.
