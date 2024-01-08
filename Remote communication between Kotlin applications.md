[⬅ Back](Home)

# Remoting between Kotlin applications

## Overview

The _KotlinW remoting libraries_ contain an opinionated multi-platform remote communication implementation based on

- boilerplate code generation using [KSP](https://kotlinlang.org/docs/ksp-overview.html)
- [kotlinx-serialization](https://github.com/Kotlin/kotlinx.serialization)
- [ktor](https://ktor.io/)

Because of the used technologies it is strictly Kotlin-specific.

## Features

- Highly type-safe remoting implementation
- multi-platform
- built on high quality libraries

## Concepts

The first step is to specify the _remote interface_ describing the contract of the remote call.

```kotlin
@SupportsRemoting
interface HelloService {
    
    companion object;
    
    suspend fun sayHello(name: String): String
}
```

The _remote host_ should expose an endpoint implementing the _remote service_:

```kotlin


```

The _remote client_ can call the _remote service_ exposed be the _remote host_:

```kotlin

```

## Setup

## Usage

### Defining _remote interfaces_

A _remote interface

> [!NOTE]
> The _remote interface_ must have a `companion object` until [KT-11968](https://youtrack.jetbrains.com/issue/KT-11968/Research-and-prototype-namespace-based-solution-for-statics-and-static-extensions) is implemented.
