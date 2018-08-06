# IBM Blockchain Starter Kit 

## Table of Contents 
- [Introduction](#introduction)
- [Tools](#tools)
  - [Toolchains](#toolchains)
- [Command Line Interfaces](#command-line-interfaces)
- [Create a Blockchain project](#create-a-blockchain-project)
  - [Chaincode Layer](1.-chaincode-layer)
  - [API Layer](api-layer)
  - [UI Layer](ui-layer)
- [Samples](#samples)

## Introduction 

This starter kit is intended to bootstrap your full-stack development experience building blockchain applications on top of Hyperledger frameworks.

A typical permissionable blockchain application stack has 3 highly coupled layers:

1. **Smart Contracts** (i.e. chaincode)for defining business logic as permissionable state transitions within the ledger
2. **REST API Server** for exposing a uniform interface to invoke smart contracts with (i.e. web)
3. **UI Interface** for creating a sensible user experience (i.e. linking buttons to api endpoints)

There are several [tools](#tools) within this kit which will allow a developer to implement, deploy, and link each layer of this stack.

There are also some [sample applications](#samples) which can demonstrate typical implementations and showcase common patterns. 

If you would like to contribute to the kit, check out our [contributing guide](https://github.com/IBM-Blockchain-Starter-Kit/IBM-Blockchain-Starter-Kit.github.io/wiki/Contributing-to-Blockchain-Starter-Kit).

## Tools

### Toolchains

For each layer of the application stack, we have created a custom [bluemix toolchain](https://console.bluemix.net/docs/services/ContinuousDelivery/toolchains_about.html#toolchains_about) template that configures the relevant development environment with version tracking and continuous integration for building/testing/deploying source code updates. 

Check out the toolchains **[here](https://github.com/IBM-Blockchain-Starter-Kit/blockchain-toolchain)**.

### Command Line Interfaces

## Create a Blockchain project
Follow the steps below to set up and deploy the chaincode, API and UI layers.

### 1. Chaincode Layer 

#### Choose your desired platform

|One-Click Toolchain Creation|Platform|Language|
|---------|----------|----------|
|[![Deploy To Bluemix](https://console.ng.bluemix.net/devops/graphics/create_toolchain_button.png)](https://console.ng.bluemix.net/devops/setup/deploy/?repository=https://github.com/IBM-Blockchain-Starter-Kit/blockchain-toolchain&branch=chaincode&platform=go&bootstrapRepo=https://github.com/IBM-Blockchain-Starter-Kit/chaincode-bootstrap.git)| Fabric | GoLang

For more details on the chaincode branch, click **[here](https://github.com/IBM-Blockchain-Starter-Kit/blockchain-toolchain/tree/chaincode)**

### 2. API Layer 
This layer is still under production. 
More details on this layer will be **[here](https://github.com/IBM-Blockchain-Starter-Kit/blockchain-toolchain/tree/api)**

### 3. UI Layer 
This layer is still under production. 

## Samples