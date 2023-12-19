[⬅ Back](Home)

Modules and dependency injection

## Overview

## Setup

## Concepts

The core building blocks of the KotlinW DI system:

- A _component_ is an object that has dependencies of other _component_s so that it can perform a certain task. The _component_'s dependencies are usually fulfilled by the injection framework.
- A _module_ is a statically defined collection of _component_s.
- A _scope_ is a statically defined collection of _modules_ (and optionally _component_s from other sources).
- A _container_ is a collection of _scope_ definitions.
- A _container instance_ is a runtime representation of a _container_.

## Usage

### Components

### Module

### Scope

### Container

## Examples
