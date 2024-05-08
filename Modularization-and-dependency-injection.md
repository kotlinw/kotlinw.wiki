[⬅ Back](Home)

# Modularization and dependency injection

## Overview

The _KotlinW modularization libraries_ implement an opinionated multi-platform, statically typed module system.
All building blocks are defined with Kotlin code elements, which are processed by a [KSP](https://kotlinlang.org/docs/ksp-overview.html) processor at compilation time.

### Setup

### Concepts

The core building blocks of the KotlinW DI system:

- A _component instance_ is a runtime object implementing a specific set of functionalities, and performing well-defined tasks.
- A _component_ is a compile-time definition describing how to create a _component instance_ at runtime. 
- _Component instances_ usually use the functionalities of other _component instances_, their _dependencies_.
  These _dependencies_ are usually fulfilled automatically by the dependency injection (DI) framework, based on
  _dependency definitions_.
- A _module_ is a statically defined collection of _components_.
- A _scope_ is a statically defined collection of _modules_ and other related functionalities.
- A _container_ is a collection of _scope_ definitions.
- A _scope instance_ is a runtime representation of a _scope_. It contains _component instances_, manages their
  lifecycle, and can be used to query the available _component instances_ by their _component type_.

### Simple example

## Usage

### Modules and components

#### Implementing components

_Component_ implementations are normal Kotlin classes.
It is recommended (but not required) for every _component_ to implement at least 1 `interface` as it decouples the
_component_'s implementation and its API.

```kotlin
// Component API
interface Adder {

    fun add(a: Int, b: Int): Int
}

// Component implementation
class AdderImpl : Adder {

    override fun add(a: Int, b: Int): Int = a + b
}
```

_Component instances_ are always singletons.

#### Modules and inline components

A _module_ is defined by a class annotated with `@Module`:

```kotlin
@Module
class Services
```

The above class defines an empty _module_ containing no _components_. \
To define an _inline component_ in the _module_ a method should be added annotated with `@Component`:

```kotlin
@Module
class MathServices {

    @Component
    fun adder(): Adder = AdderImpl()
}
```

The above _component_'s _component type_ is the return type of the method, `Adder`. Other _components_ can
reference it by this type as a dependency.\
The _implementation type_ (`AdderImpl`) is not known by other _components_ or any other part of the DI system, it
is an implementation detail of the `adder` _component_.

A _module_ can optionally import other _modules_:

```kotlin
@Module(importModules = [MathServices::class, HttpServices::class, EmailServices::class])
class AllServices
```

By importing other _modules_, the _components_ defined in these _modules_ will be available for the consumers of
_module_ `AllServices` as well.

#### Component scan and component classes

A _component class_ is another type of _component_, it is a normal Kotlin class annotated with `@Component`:

```kotlin
interface Multiplicator {

    fun multiply(a: Int, b: Int): Int
}

@Component
class MultiplicatorImpl : Multiplicator {

    override fun multiply(a: Int, b: Int): Int = a * b
}
```

_Component classes_ are made part of a _module_ by declaring them in the same `package` (or in a sub-`package`) as the
_module_ declaration, and indicating with the annotation `@ComponentScan` that the _module_ should look for _component
classes_:

```kotlin
@Module
@ComponentScan
class MathServices {
    ...
}
```

#### Component dependencies

_Components_ may use the functionalities of other _components_, these are the dependencies of the _component_.

Dependencies of _inline components_ are defined by the parameters of the _component_ definition method:

```kotlin
interface MultiplyBy2 {

    fun multiplyBy2(value: Int): Int
}

@Module
@ComponentScan
class MathServices {

    @Component
    fun adder(): Adder = AdderImpl()

    @Component
    fun multiplyBy2(adder: Adder): MultiplyBy2 =
        object : MultiplyBy2 {

            override fun multiplyBy2(value: Int): Int = adder(value, value)
        }
}
```

Dependencies of _component classes_ are defined by parameters of their primary constructor:

```kotlin
interface MultiplyBy10 {

    fun multiplyBy10(value: Int): Int
}

@Component
class MultiplyBy10Impl(
    private val multiplicator: Multiplicator
) : MultiplyBy10 {

    override fun multiplyBy10(value: Int): Int = multiplicator.multiply(value, 10)
}
```

Dependencies are resolved at compile-time by looking for available _components_ with matching _component type_. If a
dependency cannot be satisfied then a compilation error is raised.

A dependency can be one of the following kinds:

- single-value, required: defined by a non-`List` non-nullable type, like `adder: Adder`
- single-value, optional: defined by a non-`List` nullable type, like `adder: Adder?`
- multi-value, optional: defined by a `List` of the requested _component types_, like `adders: List<Adder>`
- multi-value, required: like the "multi-value, optional" but the compiler enforces that at least one instance of the
  required _component_ exists

Dependencies are resolved by normal Kotlin type compatibility checks, generics are supported as well:

```kotlin

interface ResourceLoader<in T : Any> {

    fun read(location: T): ByteArray
}

@Component
class ClasspathResourceLoader : ResourceLoader<ClasspathPath> {
    ...
}

@Component
class FileSystemResourceLoader : ResourceLoader<FileSystemPath> {
    ...
}

@Component
class SomeComponent(
    private val resourceLoaders: List<ResourceLoader<*>>
) {

    init {
        require(resourceLoaders.size >= 2)
    }
}
```

### Scopes

### Containers

### Scopes instances

#### Creating scope instances

#### External components

#### Component lifecycle

#### Child scopes
