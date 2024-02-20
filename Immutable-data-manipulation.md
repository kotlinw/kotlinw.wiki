[⬅ Back](Home)

# Immutable data

## Overview

## Rationale

In multi-threaded environments, the use of mutable data can pose several challenges:

- **Race conditions**: When multiple threads access shared data and try to change it concurrently, an unexpected
  outcome may occur. This is known as a data race or race condition and is one of the most common issues with mutable
  data in a multi-threaded environment.
- **Atomicity Violations**: Atomicity refers to the concept that an operation either successfully completes entirely or
  not at all. When a thread is in the process of updating shared mutable data but has not completed the operation fully
  yet, other threads that read the data during this time will obtain incorrect values.
- **Memory Consistency Errors**: Memory consistency errors occur when different threads have different therefore
  inconsistent views of the same shared mutable data.\
  The changes made by a thread may not be visible to other threads for various reason, for example "Out-of-Order
  Execution" optimizations in modern CPUs, the usage of local caches in multi-core or multi-processor systems, compiler
  optimizations (like instruction reordering).
- **Code Complexity**: Synchronizing access to mutable data can make the code more complex and harder to reason about.
  It increases the cognitive load for developers and potentially the chance of making errors.

To address these challenges, one could use synchronization techniques like locks, semaphores, monitors etc.
Careful attention to detail is required to manage locks correctly. It increases code complexity, making it more
difficult to maintain, test, and debug. It can also lead to deadlock, starvation, or even performance degradation:

- **Deadlocks**: When using locks to guard the concurrent modification of mutable shared state, two or more threads can
  become indefinitely blocked waiting for each other to release locks, effectively halting program execution.
- **Starvation**: A thread may wait for a lock to be released for a long time, thus is unable to make progress with its
  own task.
- **Performance degradation**: Overuse of locks for synchronization can result in thread contention and can degrade
  performance. Threads may spend a significant amount of time waiting for locks to be released instead of doing
  productive work.

An alternative approach is using immutable data structures, offering several key advantages in multi-threaded and
concurrent environments:

- **Thread-Safety**: Immutable data structures are thread-safe by nature because once they're created, they cannot be
  changed. Therefore, there's no need for synchronization to prevent race conditions or other forms of corruption due to
  concurrent access.
- **Predictability**: Immutable objects are more predictable since they do not change state after being created. This
  simplifies debugging and reasoning about the program's behavior.
- **Hash-Code Stability**: Given that immutable objects cannot change their state, their hash-code remains constant.
  This makes them ideal candidates for usage as keys in hash-based collections like HashMap or HashSet.
- **Easier to Parallelize**: With immutable data structures, you don't have to worry about the complexities involved in
  synchronizing mutable data when programming in a parallel or distributed environment. You can pass around references
  to an immutable object without worrying about other threads or processes altering the data.
- **No Aliasing Issues**: Immutable objects can be freely shared or aliased, because they won’t be changed after
  creation. It doesn't matter how many references to the object exist.
- **Helps in Functional Programming**: Immutable data structures are a fundamental component of functional programming,
  where immutability is necessary to ensure that functions are pure (i.e., do not have side effects).

There are other, framework-specific advantages of using immutable data. For example Jetpack Compose, Android's modern UI
toolkit, is based on reactive programming paradigm where the UI is a reflection of the state of your application, and
any state changes should automatically update the UI. Immutable data brings several advantages in this context:

- **Simplicity**: With immutability, when your app's state changes, you replace the old state with the new one instead
  of modifying it. This way, you avoid complex update logic and keep your state management simple and easy to reason
  about.
- **Consistent UI state**: Because state objects are not updated in place, they remain in a consistent state. This
  minimized risk allows Compose to fully leverage Kotlin's coroutines and Flow for concurrency and state propagation.
- **Optimized Redraw**: Jetpack Compose takes advantage of structural identity of objects. This means, if the input to a
  composable function (state) stays the same instance, Compose can skip executing some code paths leading to optimized
  UI redraws. If mutable data were used, Compose would have to check each property individually which can be costly.
- **Debugging**: As state transitions clearly happen from one state object to another, logging these transitions can
  help a great deal in understanding the flow of state changes and simplifying debugging.

However, there are a few disadvantages associated with usage of immutable data:

- **Memory Usage**: Each time an immutable object is changed, a new object gets created because we can't alter the
  existing one. This can lead to excessive memory usage, especially for frequent modifications or large data structures.
- **Processing Time**: Similarly, creating new objects every time a change is needed can be more time-consuming than
  modifying an existing mutable data structure.
- **Garbage Collection**: Due to the frequent creation and destruction of objects, there may be additional pressure on
  the garbage collector of a language's runtime environment, which can lead to performance issues. Fortunately garbage
  collectors are getting more and more efficient continuously.
- **Complexity**: Implementing efficient algorithms using immutable data structures can be more complex (although these
  are usually the implementation details of the libraries providing these data structures). Typical strategies involve
  using clever internal data representation (like structural sharing in *persistent data structures*) to diminish
  memory and computational overhead.
- **Unusual API with Method Chaining**: Since immutable data structures do not change their state, performing multiple
  operations often requires method chaining. Each operation returns a new instance that reflects the change, which can
  then be used for the next operation. This could lead to a perception of complexity compared to an in-place
  modification of mutable structures.

*kotlinw-immutator* helps to reduce the latter disadvantage by offering a seemingly mutable representation of the
underlying immutable data. \
Demonstrating the provided functionality with Kotlin pseudocode, instead of

```kotlin
data class Person(val name: String)

data class PersonStore(val persons: PersistentList<Person>, val version: Int)

fun addNewPerson(personStore: PersonStore, newPersonName: String): PersonStore =
    personStore.copy(
        persons = personStore.persons.add(Person(newPersonName)),
        version = personStore.version + 1
    )
```

we can write

```kotlin
// Pseudocode for explanatory reasons, the real usage of kotlinw-immutator is slightly different

data class Person(val name: String)

data class PersonStore(val persons: List<Person>, val version: Int)

fun addNewPerson(personStore: PersonStore, newPersonName: String): PersonStore =
    personStore.mutate {
        persons.add(Person(newPersonName))
        version++
    }
```

The latter one is more readable (therefore easier to reason about), and the difference is even more obvious in case of
more complex classes with deeply nested references, and when performing more complex operations on them.
