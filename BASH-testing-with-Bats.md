# BATS Testing Framework

## What is BATS?



## Installing BATs

## Stubbing

## BATs Resources
Once you have installed Bats, you will have access to the bats manuals

```
$ man 1 bats 
$ man 7 bats
```

### Lessons from hours of debugging:
1. Stubbing only applies to bats `run <program>` context
2. Stubbing is not applied to expressions within `$()` stored in variables
3. Environment variables will be effective within script executed in `bats run` context only if exported within the test, but will be effective without being exported in the test when executed in bash `source <program>` context
4. Stubbing commands within tests may interfere with identical commands used in setup hook
5. Stub state is saved locally in the file structure, which can lead to unexpected behavior
> If you hit number 5, there is now a cleanup_stubs helper which you can add to the teardown function. (JT)
