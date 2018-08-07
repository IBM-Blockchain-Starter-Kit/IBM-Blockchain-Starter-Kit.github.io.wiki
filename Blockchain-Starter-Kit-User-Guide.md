# IBM Blockchain Starter Kit 

## Table of Contents 
- [Introduction](#introduction)
- [Tools](#tools)
  - [Toolchains](#toolchains)
  - [Command Line Interfaces](#command-line-interfaces)
- [Samples](#samples)
  - [Example 1](#example-1)

## Introduction 

This starter kit is intended to bootstrap your full-stack development experience building blockchain applications on top of Hyperledger frameworks.

A typical permissionable blockchain application stack has 3 highly coupled layers:

1. **Smart Contracts** (i.e. chaincode) for defining business logic as permissionable state transitions within the ledger
2. **REST API Server** for exposing a uniform interface to invoke smart contracts with (i.e. web)
3. **UI Interface** for creating a sensible user experience (i.e. linking buttons to api endpoints)

There are several [tools](#tools) within this kit which will allow a developer to implement, deploy, and link each layer of this stack.

There are also some [sample applications](#samples) which can demonstrate typical implementations and showcase common patterns. 

If you would like to contribute to the kit, check out our [contributing guide](https://github.com/IBM-Blockchain-Starter-Kit/IBM-Blockchain-Starter-Kit.github.io/wiki/Contributing-to-Blockchain-Starter-Kit).

## Tools

### Toolchains

For each layer of the application stack, we have created a custom [bluemix toolchain](https://console.bluemix.net/docs/services/ContinuousDelivery/toolchains_about.html#toolchains_about) template that configures the relevant development environment with version tracking and continuous integration for building/testing/deploying source code updates. 

Check out the toolchains [**here**](https://github.com/IBM-Blockchain-Starter-Kit/blockchain-toolchain).

### Command Line Interfaces (WIP)

We have built a comprehensive build-test-deploy framework for developing smart contracts within Hyperledger frameworks. This framework is used within the delivery pipelines created by the bluemix toolchains in this kit.  We are planning on releasing a contained CLI which employs these scripts soon!

Check out the scripts [**here**](https://github.com/IBM-Blockchain-Starter-Kit/build-lib).

## Samples

### Example 1