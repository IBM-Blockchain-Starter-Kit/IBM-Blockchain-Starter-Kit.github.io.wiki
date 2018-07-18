# BATS Testing Framework
### Lessons from hours of debugging:
1. Stubbing only applies to bats `run <program>` context
2. Stubbing is not applied to expressions within `$()` stored in variables
3. Environment variables will be effective within script executed in `bats run` context only if exported within the test, but will be effective without being exported in the test when executed in bash `source <program>` context
4. Stubbing commands within tests may interfere with identical commands used in setup hook
5. Stub state is saved locally in the file structure, which can lead to unexpected behavior
> Number 5 would definitely be nice to fix/work around somehow. There's an [issue open](https://github.com/jasonkarns/bats-mock/issues/3) already and it might be possible to contribute a fix, and/or create our own helper function to do some stub clean-up. Probably worth opening our own issue for this. (JT)

### Concerns about efficiency of testing:
My understanding of unit testing is that we eliminate all external dependencies (using stubs) with a goal of ensuring that all portions of the code are being exercised and are producing expected results with varying inputs.
There is very little conditional logic in a majority of our codebase and many of our functions don't take input. This means that many of our unit tests are simply chains of stubs. It seems like we are at a point where we are confident our script is working as intended but are stuck debugging bats syntax itself.
> Getting the right level of stubbing right is more an art rather than science (and much debated) however for our scripts, stubbing things like curl and go, which are otherwise completely out of our control, seems to be about right. For example, this lets the test force our scripts into error states, which would otherwise only happen rarely, most likely when an end user is trying to run a build. Automating the tests means that we should be confident that the scripts continue to work as intended when other people modify them in the future _and_ should document how the scripts are intended to work in the process! (JT)
