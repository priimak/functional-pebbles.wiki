Functional pebbles is a set of classes intended to facilitate programming functional style in Java. Many of the classes copy functionality from similarly named classes in Scala, others are static functions that mimic built-in Scala functionality. Unlike in [vavr](https://www.vavr.io/) they behave **exactly** as they do in Scala. They are:

1. [_Try_](https://javadoc.io/doc/xyz.devfortress.functional.pebbles/functional-pebbles-core/latest/xyz/devfortress/functional/pebbles/Try.html) (aka _Error_) monad.
2. [_Tuple_](https://javadoc.io/doc/xyz.devfortress.functional.pebbles/functional-pebbles-core/latest/xyz/devfortress/functional/pebbles/Tuple.html) pair of values holding class.
3. [_TryFunction_](https://javadoc.io/doc/xyz.devfortress.functional.pebbles/functional-pebbles-core/latest/xyz/devfortress/functional/pebbles/TryFunction.html) function `X->Try<Y>` with methods `map(...)` and `flatMap(...)` for composition.
3. [_Collectionz_](https://javadoc.io/doc/xyz.devfortress.functional.pebbles/functional-pebbles-core/latest/xyz/devfortress/functional/pebbles/Collectionz.html) additional utilities for collections.
