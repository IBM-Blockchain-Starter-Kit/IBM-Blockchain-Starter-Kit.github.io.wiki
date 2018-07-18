# BATS Testing Framework
### Lessons from hours of debugging:
* Stubbing only applies to bats `run <program>` context
* Stubbing is not applied to expressions within `$()` stored in variables
* Environment variables will be effective within script executed in `bats run` context only if exported within the test, but will be effective without being exported in the test when executed in bash `source <program>` context
* Stubbing commands within tests may interfere with identical commands used in setup hook
Several times ran into issue that the bats run context doesn’t raise errors, despite checking bats status variable
* Stub state is saved regardless of test results, which leads to unexpected behavior

### Concerns about efficiency of testing:
My understanding of unit testing is that we eliminate all external dependencies (using stubs) with a goal of ensuring that all portions of the code are being exercised and are producing expected results with varying inputs.
There is very little conditional logic in a majority of our codebase and many of our functions don't take input. This means that many of our unit tests are simply chains of stubs. It seems like we are at a point where we are confident our script is working as intended but are stuck debugging bats syntax itself.