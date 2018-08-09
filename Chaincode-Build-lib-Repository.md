**Table of Contents**  
[About the Build-lib](All-About-the-Build-lib)

# All About the Build-lib

The Build-lib Repository is contains the scripts that prepare, build, test, and deploy your chaincode. When each l

# Environment Variables 

# BATS Testing Framework

## What is Bats?
Bats, or Bash Automated Testing System,is the testing framework that we use to produce tests for our scripts in the build-lib repository.

## Installing BATs

1.	git clone https://github.com/bats-core/bats-core.git
2.	cd bats
3.	./install.sh /usr/local 

Note – Bats can also be installed using Homebrew, the npm package or in Docker. Visit the repository’s README

## Setting up a Bats file
## Running and Analyzing a Test 
•	Check mark for passed test “x” for failure
•	Exits with a 1 for failure and 0 for pass
  **Sample output:**
  ```
  x name of test one
  :heavy_check_mark: name of test two 

  2 tests, 1 failures 
  ```

Bats is TAP-compliant: 
	Automatic when not connected to terminal 
	To force TAP use “--tap” :
```
  bats --tap test.bats 
```
**Sample output:**
```
  1..2
  ok 1 name of test one
  ok 2 name of test two 
```

## Stubbing

## BATs Resources
**Once you have installed Bats, you will have access to the bats manuals:**
```
$ man 1 bats 
$ man 7 bats
```
**Further documentation is provided on the Bats Repositories:**

Bats-core repository README: https://github.com/bats-core/bats-core/blob/master/README.md 
Original Bats repo wiki: https://github.com/sstephenson/bats/wiki/  
Original Bats repo README:https://github.com/sstephenson/bats/blob/master/README.md

## Important things to note:
1. Stubbing only applies to bats `run <program>` context
2. Stubbing is not applied to expressions within `$()` stored in variables
3. Environment variables will be effective within script executed in `bats run` context only if exported within the test, but will be effective without being exported in the test when executed in bash `source <program>` context
4. Stubbing commands within tests may interfere with identical commands used in setup hook
5. Stub state is saved locally in the file structure, which can lead to unexpected behavior
> If you hit number 5, there is now a cleanup_stubs helper which you can add to the teardown function. (JT)