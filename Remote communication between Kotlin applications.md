[⬅ Back](Home)

# Remoting between Kotlin applications

## Overview

The _KotlinW remoting libraries_ contain an opinionated multi-platform remote communication implementation based on

- boilerplate code generation using [KSP](https://kotlinlang.org/docs/ksp-overview.html)
- [kotlinx-serialization](https://github.com/Kotlin/kotlinx.serialization)
- [ktor](https://ktor.io/)

Because of the used technologies it is strictly Kotlin-specific.

## Concepts

The first step is to specify the _remote interface_ describing the contract of the remote call.

```kotlin
@SupportsRemoting
interface HelloService {
    
    companion object;
    
    suspend fun sayHello(name: String): String
}
```

> [!NOTE]
> The _remote interface_ must have a `companion object` until [KT-11968](https://youtrack.jetbrains.com/issue/KT-11968/Research-and-prototype-namespace-based-solution-for-statics-and-static-extensions) is implemented.

## Setup

## Usage

### Defining _remote interfaces_

