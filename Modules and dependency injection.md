[⬅ Back](Home)

Modules and dependency injection

## Overview

KotlinwW modules are built on a simple compile-time statically defined module system, based on KSP.

## Concepts

The core building blocks of the KotlinW DI system:

- A _component_ is a definition to create a _component instance_ to perform a well-defined task at runtime. _Components_ usually use the functionalities of other _components_, their _dependencies_. These _dependencies_ are usually fulfilled automatically by the dependency injection (DI) framework, based on the _dependency definition_.
- A _module_ is a statically defined collection of _components_.
- A _scope_ is a statically defined collection of _modules_ (and optionally _components_ from other sources).
- A _container_ is a collection of _scope_ definitions.
- A _scope instance_ is a runtime representation of a _scope_. It contains _component instances_, manages their lifecycle and can be used to query the available _components_ by the _components' type_.

## Setup

## Usage

### Component definitions

### Module definitions

### Scope definitions

### Container definitions

### Instantiating scopes
