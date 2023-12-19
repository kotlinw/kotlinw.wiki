[⬅ Back](Home)

Modules and dependency injection

## Overview

KotlinwW modules are built on a statically defined module system. \
The core implementation is compile-time, based on KSP.

## Concepts

The core building blocks of the KotlinW DI system:

- A _component_ is a compile-time definition describing how to create a _component instance_ at runtime to perform a
  well-defined task. _Components_ usually use the functionalities of other _components_, their _dependencies_. These
  _dependencies_ are usually fulfilled automatically by the dependency injection (DI) framework, based on the
  _dependency definition_.
- A _module_ is a statically defined collection of _components_.
- A _scope_ is a statically defined collection of _modules_ (and optionally _components_ from other sources).
- A _container_ is a collection of _scope_ definitions.
- A _scope instance_ is a runtime representation of a _scope_. It contains _component instances_, manages their
  lifecycle and can be used to query the available _components_ by the _components' type_.

## Setup

## Usage

### Implementing components

_Component_ implementations are normal Kotlin classes.
It is recommended (but not required) for every _component_ to implement at least 1 interface as it decouples the
_component_ implementation and the _component type_.

```kotlin
// Component interface
interface Calculator {

    fun add(a: Int, b: Int): Int
}

// Component implementation
class CalculatorImpl : Calculator {

    override fun add(a: Int, b: Int): Int = a + b
}
```

### Modules

A _module_ is defined by a class annotated with `@Module`:

```kotlin
@Module
class Services
```

The above class defines an empty _module_ containing no _components_. \
To define an _inline component_ in the module a method should be added annotated with `@Component`:

```kotlin
@Module
class Services {

    @Component
    fun calculator(): Calculator = CalculatorImpl()
}
```

The above _component_'s _component type_ is `Calculator`, other _components_ can reference it by this type.\
The
_implementation type_ (`CalculatorImpl`) is not known by other _components_ or any other part of the DI system, it is an
implementation detail of the `calculator` _component_.

### Components

There are 3 types of components:

- _inline components_ defined in _modules_
- _component classes_ defined as a normal class
- _external components_ provided as input when creating a _scope_ instance

### Scopes

### Containers

### Scopes instances

#### Creating scope instances

#### External components
