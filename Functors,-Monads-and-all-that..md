## Introduction

The most important element of _functional-pebbels_ library is a `Try` monad. But what is a _monad_? By now a huge number of tutorials are available online devoted to this topic. What follows is another take on this topic.

First we look at what are the so called _effectful_ values and types. Then we look at functions that operate upon effectul values. They, together with laws that govern them, form abstract concepts of _functor_, _applicative_ and _monad_ in this order, each following one is a refinement of the previous one.

Note that code in the text below is often written in Java-like pseudo-code. The reason for that is absence of Higher Kinded Types (HKT) in Java that would allow to express ideas presented in the text in valid code.

## Effectful Values

Consider an object of type `List<String>` or `Optional<Integer>` and so on. The second example can be read as `Optional` of `Interger`. In general `F<A>` read as `F` of `A`. Inside of such object might be something of type `A` and then something else, which is not `A`. That something, `F` minus `A` (in a set-theoretical notation written as `F \ A`) is known as an _effect_. Value of such type is known as _effectful value_. It can be difficult sometimes to ping down what that something else is but it is clearly there. 

For `List<String>` that something is a structure in which stings are arranged inside, i.e. a list with an index and a host of methods to manipulate and inspect what is inside. Notice that `List<String>` might not actually contain any elements inside, i.e. that is an empty list and yet designation `<String>` still has meaning because that something which is not a string is still there with ability and constraints to hold strings. 

Similarly for `Optional<Integer>` that something else is even more abstract and it is the _optionality_ of the integer value. Variable of such type can contain integer wrapped inside of `Optional` or nothing. An instance of such type can be created by calling `Optional.of(...)` or `Optional.ofNullable(...)`. In the classical Category theory `Optional.of(...)` is a function known as `pure: A ⟶ Optional<A>`. This function takes an object of type `A` and _lifts_ it up into effectful world of `Optional` effect. For list `pure(...)` function is simply a constructor.

Once lifted into any given effect we discover that there are common patterns of changing one effectful value into another. These patterns distilled to their abstract core are what is know as Functors, Applicatives, Monads and so. In Java because of lack of support for Higher Kinded Types they cannot be expressed as common independent traits (or interfaces) and always have to be attached to a specific `F<A>` type.

Another way of thinking about effects is in terms of computations that can be performed on effectful values. The effects become manifest through application of specific functions (aka. _effectful compuations_). When we look below at methods `map(...)`, `ap(...)` and `flatMap(...)` depending a particular effect type they will have a different behavior specific to that type and an effect contained within.

There are two commonly used effect encoding types in standard Java API. They are `List<T>` and `Optional<T>`. Library functional-pebbels introduces another one `Try<T>`. Once value or values of type `<T>` is put inside of one these objects it can be taken out and brought back to the usual imperative programming world, for example for `Optional<T>` and `Try<T>`  you can call method `get()` to do so. If, however, we restrict ourselves to functions that return effectful values such as `map(...)` or `flatMap(...)` and so on that are discussed below, then our program lives in the world of effective computations. For different types meaning of these functions (`map(...)` etc.) varies and that meaning is how different effects express themselves.

[[/images/effects.svg|effects]]

## Functor

Functor is:

* **F&lang;A&rang;** - effectful type
* Method **map: F&lang;A&rang; ⟶ (A ⟶ B) ⟶ F&lang;B&rang;**

With two laws for the `map(...)` function.

* `map(fa, id) = fa`, where `id` is identity function. This is known as _identity morphism law_.
* `map(fa, f ∘ g) = map(map(fa, g), f)`. This is known as _preservation of composition of morphisms_.

Where `∘` is a function composition. If `f: B ⟶ C` and `g: A ⟶ B` then `f ∘ g: A ⟶ C` and `f ∘ g = λ.x ⟶ f(g(x))`.

Java `List<A>` is a functor. Indeed you can write 

```java
List<String> result = List.of(1, 2, 3).map(x -> "x = " + x)
```

Here `map(...)` is written in _infix_ position but it does have the same two arguments, `List<Integer>` to the left of itself and function `Integer -> String` on the right. Its application produces `List<String>`.

For lists meaning of the function `map(...)` is quite obvious. It _maps_ each element in a list to a new element in some other list. For `Optional` this could be a bit trickier. Let try to imagine what that cold be. 

In Java when looking at a newly constructed `Optional` it is not immediately obvious it is a really a thing of two exclusive possible types. Such types are known as _Sum Types_ and a part of larger so called _Algebraic Data Types_ (ADT) [[2](https://medium.com/@shannonbarnes_85491/algebraic-data-types-in-scala-701f3227fe91)]. If `Optional<Integer>` contains an integer then it really could be `new Some<Integer>(...)` and if it does not contain anything that it could be `new Nothing<Integer>()`. The actual implementation can be different but conceptually it is exactly what that is. 

Type `Try` provided by the functional-pebbels library is also a functor as it contains method [map(...)](https://javadoc.io/static/xyz.devfortress.functional.pebbles/functional-pebbles-core/1.0.0/xyz/devfortress/functional/pebbles/Try.html#map(xyz.devfortress.functional.pebbles.ThrowingFunction)). It is an effectful type with effect being the error, object of type `Throwable`. Thus `Try<A>` contains either value of type `A` or an error. Let spell it out in abbreviated form

```java
abstract class Try<A> {
    public abstract <B> Try<B> map(Function<A, B> f);
}

class Success<A> extends Try<A> {
    A a;
    public <B> Try<B> map(Function<A, B> f) {
        return Success<>(f.apply(a));
    }
}

class Failure<A> extends Try<A> {
    Throwable error;
    public <B> Try<B> map(Function<A, B> f) {
        return (Try<B>) this;
    }
}
```

Notice that function `f` is called only if this instance of `Try` is a `Success`. If it is `Failure`, then function `f` is never called and it itself is returned. By looking at this code it is easy to see that the above mentioned two laws for `map(...)` are indeed satisfied.

## Applicative Functor

Applicative is a Functor that in addition to function `map(...)` has following two functions

* **pure: A ⟶ F&lang;A&rang;**
* **ap: F&lang;A ⟶ B&rang; ⟶ F&lang;A&rang; ⟶ F&lang;B&rang;**

With four laws:

* `ap(pure(id), fa) = fa` - applying identity function is itself an identity operation.
* `ap(pure(f), pure(x)) = pure(f(x))` - homomorphism law.
* `ap(f, pure(x)) = ap(pure(λ.g ⟶ g(x)), f)` - interchange law.
* `ap(ap(ap(pure(∘), u) v) w) = ap(u, ap(v, w))` - composition law.

The first function `pure(...)` we know and it is simply a constructor. The second one `ap(...)` is what makes this an applicative. The reason that it is a functor is because function `map(...)` that defines functor can be implemented through use of `app(...)`. As name of the function suggests `ap(...)` it applies function `A ⟶ B` wrapped in the `F` effect to value contained in the `F<A>` and produces `F<B>`. 

Like for functors these laws are just simple manifestations of `ap(...)` function signature. Simply looking at the signature there is almost no other way to write these laws except the way they are written above. Lets look at them one by one to see that it is so.

#### Applying identity function is itself an identity operation

```
ap(pure(id), fa) = fa
```

`id` is an identify function `λ.x ⟶ x`. Hence from signature it follows **ap: F&lang;A ⟶ A&rang; ⟶ F&lang;A&rang; ⟶ F&lang;A&rang;** and since `id` simply returns its argument the only way to produce `F<A>` as a result is simply return second argument to the `ap(...)` function, which is `fa`.

#### Homomorphism law

```
ap(pure(f), pure(x)) = pure(f(x))
```

Let say `x` is a value of type `A`. Then `pure(x)` makes `F<A>`. Function `f` maps values form type `A` to some type `B`. Therefore result of above expression is value of type `F<B>`. The only way to produce is such value is to apply `f` to `x` (i.e. `f(x)`) and lift result to `F<B>` by calling `pure(...)`, i.e. `pure(f(x))`. 

#### Interchange law

```
ap(f, pure(x)) = ap(pure(λ.g ⟶ g(x)), f)
```

`f` is of type `F<A ⟶ B>`, thus inside there is a real function `f'(x)` of type `A ⟶ B`. Hence we can write `f = pure(f')`. Then above expression to the left of equals sign becomes `ap(pure(f'), pure(x))`, which we know evaluates to `pure(f'(x))` from the Homomorphism  law. And expression to the right of equals sign becomes `ap(pure(λ.g ⟶ g(x)), pure(f'))` which evaluates to `pure((λ.g ⟶ g(x))(f'))` and thus `pure(f'(x))`. This proves the equality. Note that even if `f` which is of type `F<A ⟶ B>` does not actually contain any function inside as in the example case of `Optional.empty()` we want to this rule to stand to be consistent with the case when `f = pure(f')`.

#### Composition law

```
ap(ap(ap(pure(∘), u) v) w) = ap(u, ap(v, w))
```

This is bit harder to read because function `ap(...)` is not used here in infix notation. In Haskell this is an infix right associative function written as `<*>` and so expression above becomes `pure(∘) <*> u <*> v <*> w = u <*> (v <*> w)` [[3]](https://en.wikibooks.org/wiki/Haskell/Applicative_functors#The_Applicative_class). 

Lets unwrap it step by step. Function call `ap(pure(∘), u)` is evaluated first. Note that `∘` is a function that combines other functions. Hence `u` must be of type `F<B ⟶ C>`. For simplicity sake we assume that `u = pure(u')` where `u'` has type `B ⟶ C`. Therefore `ap(pure(∘), u)` becomes `ap(pure(∘), pure(u'))` which gives `pure(u' ∘)`. The thing inside of `pure(...)` here is still a function that is awaiting second argument. 

Now we evaluate `ap(ap(pure(∘), u) v)` which reduces to `ap(pure(u' ∘), v)`. Like we `u` we can assume `v = pure(v')` where `v'` has type `A ⟶ B` and so `ap(pure(u' ∘), v)` reduces to `ap(pure(u' ∘), pure(v'))` which returns `pure(u' ∘ v')`. Here function inside of `pure(...)` has type `A ⟶ C` and can be written in lambda function form like so `λ.x ⟶ u'(v'(x))`. 

Now we move to the most outermost operation `ap(pure(λ.x ⟶ u'(v'(x))), w)`. Since first argument of `ap(...)` here has type `F<A ⟶ C>` that means that `w` has type `F<A>` which we can assume to be `pure(w')`. This reduces `ap(pure(λ.x ⟶ u'(v'(x))), w)` to `ap(pure(λ.x ⟶ u'(v'(x))), pure(w'))` which returns (again based on homomorphism law) `pure((λ.x ⟶ u'(v'(x)))(w'))` which is simply `pure(u'(v'(w')))`. 

Looking at the expression to the right side of equal sign in composition law and assuming that each argument is a function or a value lifted by `pure(...)` it is easy to see that it evaluates to the same `pure(u'(v'(w')))`. This "proves" composition law. Word "proves" is used here to indicate the fact that arguments `u`, `v` and `w` do not have to be things lifted into the effectful world by calling `pure(...)` and if they are not there is no way to prove this law, which is why it is called a law.

#### Example

Lets see an example where such things might naturally happen in the code. Let imagine that we have database of employees. A function

```java
Optional<Double> getSalary(String employeeId)
```

returns salary of the employee identified it his or her id. If such employee does not exist in the database then returned value is `None` (or `Optional.empty()`. Another function

```java
Optional<Double> getPercentBonus(String departmentId)
```

returns percentage of the employee salary that is used to compute his bonus. This percentage is linked to the id of the department where that employee works. This function likewise might return `Optional.empty()` if such department does not exist. Given these two values

```java
Optional<Double> salary = getSalary(...);
Optional<Double> percentBonus = getPercentBonus(...);
```

If `Optional` was applicative we could compute the actual bonus amount like so

```java
Optional<Function<Double, Double>> bonusPayoutFunction = 
    salary.map(salaryAmount -> (Function<Double, Double>) bonusPercent -> salaryAmount * bonusPercent);
bonusPayoutFunction.ap(percentBonus)
```

Alas, such function does not exist in `Optional`. Nevertheless since `Optional` is a monad function `ap(...)` can be implemented in terms of monadic function `flatMap(...)`.

#### Applicative is a Functor

Applicative it is also a regular Functor because `map(F<A>, A -> B)` can be defined in through `ap(...)` function.

```java
interface Applicative<A> {
    static <T> Applicative<T> pure(T a) { ... }

    <B> Applicative<B> ap(Applicative<Function<A, B>> ff);

    <B> Applicative<B> map(Function<A, B> f) {
        return ap(pure(f))
    }
```

Hence _every Applicative is also a Functor_.

#### Alternative form for Applicative

Applicative sometimes defined in term of another function `zip(...)` that combines two applicatives into one applicative of tuple of values.

**zip: F&lang;A&rang; ⟶ F&lang;B&rang; ⟶ F&lang;Tuple&lang;A, B&rang;&rang;**

For example it is reasonable to have such function for two `Optional` values `Optional<A>` and `Optional<B>`. If any of these two `Optional` are empty then result is also an empty `Optional`, otherwise is `Optional` containing the tuple. Function `zip(...)` can be implemented through `ap(...)`

```java
<A, B> F<Tuple<A, B>> zip(F<A> fa, F<B> fb) {
    return ap(fa.map(a -> (Function<B, Tuple<A, B>>) b -> Tuple(a, b)), fb);
}
```

Likewise we can define `ap(...)` through `zip(...)`.

```java
<A, B> F<B> ap(F<Function<A, B>> ff, F<A> fa) {
    return zip(ff, fa).map(f_a -> f_a._1.apply(f_a._2));
}
```

## Monad

Monads are Applicative Functors with additional method `flatMap(...)`.

* **flatMap: F&lang;A&rang; ⟶ (A ⟶ F&lang;B&rang;) ⟶ F&lang;B&rang;**

And three laws

* `flatMap(pure(x), f) = f(x)` - left identity
* `flatMap(m, pure) = m` - right identity
* `flatMap(flatMap(m, f) g) = flatMap(m, λ.x ⟶ flatMap(f(x), g))` - associativity

There are good reasons for these laws and they are discussed in great detail in context of Haskell in [[4](https://wiki.haskell.org/Monad_laws)]. Like for functors they naturally fall out of from the `flatMap(...)` function signature.

#### Left identity

```
flatMap(pure(x), f) = f(x)
```

If `x` if a of type `A`, then `pure(x)` has type `F<A>` and `f` has type `A ⟶ F<B>`. Like with function `map(...)` in functor there is no other way to produce `F<B>` except by applying `f` to `x`, i.e. `f(x)`.

#### Right identity

```
flatMap(m, pure) = m
```

Assume `m = pure(m')` then `flatMap(m, pure)` becomes `flatMap(pure(m'), pure)`. From left identity law it gives `pure(m')` and that is exactly equals `m`. Hence right identity can be proved for `m = pure(m')` and is a law for general case. 

#### Associativity

```
flatMap(flatMap(m, f) g) = flatMap(m, λ.x ⟶ flatMap(f(x), g))
```

We follow the same rule as above. `m = pure(m')`, then `flatMap(m, f)` becomes `flatMap(pure(m'), f)` which gives `f(m')` and then outer `flatMap(...)` becomes `flatMap(f(m'), g)`. Now in the expression to the right of the equal sign `flatMap(m, λ.x ⟶ flatMap(f(x), g))` becomes `flatMap(pure(m'), λ.x ⟶ flatMap(f(x), g))` which gives `(λ.x ⟶ flatMap(f(x), g))(m')` evaluation of which returns `flatMap(f(m'), g)`. Thus both sides evaluate to the same value. For `m = pure(m')` this law can be proved. In general case, however, it is defined as a law to which `flatMap(...)` must obey in order to define a monad.

#### Monad is Applicative

We can now derive `ap(...)` function as it is defined in applicative from `flatMap(...)`. Just following the function signature we can write

```
F<A ⟶ B> f = ...
F<A> a = ...
ap(f, a) = flatMap(a, λ.x ⟶ f.map(f' ⟶ f'(x)))
```

It is trivial to see that both sides compute to value of type `F<B>`. It is, however, a bit more tedious but doable to prove that function `ap(...)` defined in this way obeys all of the applicative laws. Actual verification of that is left as an exercise to the reader.

Since monad is applicative it is also a functor. Looking at function `map : F<A> ⟶ (A ⟶ B) ⟶ F<B>` vs `flatMap : F<A> ⟶ (A ⟶ F<B>) ⟶ F<B>` there is a distinction that needs to be pointed out. In case of `map(...)` effect contained in the first argument is preserved in the transformation, i.e. function `A ⟶ B` only changes value contained in the effect `F<A>` but exerts no control of the effect. Function `flatMap(...)` on the other hand gives control over the resulting effect to the function `A ⟶ F<B>` itself.

#### Example `Try<A>`

```java
abstract class Try<A> {
    public abstract <B> Try<B> map(Function<A, B> f);
    public abstract <B> Try<B> flatMap(Function<A, Try<B>> f);
}

class Success<A> extends Try<A> {
    A a;
    public <B> Try<B> map(Function<A, B> f) {
        return Success<>(f.apply(a));
    }

    public <B> Try<B> flatMap(Function<A, Try<B>> f) {
        return f.apply(a);
    }
}

class Failure<A> extends Try<A> {
    Throwable error;
    public <B> Try<B> map(Function<A, B> f) {
        return (Try<B>) this;
    }

    public <B> Try<B> flatMap(Function<A, Try<B>> f) {
        return (Try<B>) this;
    }
}
```

Operations `map(...)` and `flatMap(...)` in `Try` and `Optional` monads encode branching of the computation. 

 For example consider a case of application that keeps track of people and their loans. Given a social security number you can retrieve person data by calling `db.getPerson(String ssn)`. This function returns a `Person` object or `null` if such person does not exits in the system. To obtain a let say mortage loan you would call `person.getMortgageLoan()` which would return `Loan` object or `null` if person does not have a mortgage. For the sake of simility we assume that person can have only one such loan. A common patter to obtain let say mortage loan amount would be

```java
Double getMortgageLoanAmount(String ssn) {
    Person person = db.getPerson(ssn)
    if (person == null) {
        return null;
    } else {
        Loan loan = person.getMortgageLoan();
        if (loan == null) {
            return null;
        } else {
            return load.getLoanAmount();
        }    
    }
}
```

If we modify functions `getPerson(...)` and `getMortgageLoan()` to return `Optional<Person>` and `Optional<Loan>` respectively, then above code can be rewriten like so

```java
Double getMortgageLoanAmount(String ssn) {
    return db.getPerson(ssn)
        .flatMap(Person::getMortgageLoan)
        .map(Loan::getLoanAmount)
        .orElse(null);
}
```

Even better we can make `getMortgageLoanAmount(...)` return `Optional<Double>`

```java
Optional<Double> getMortgageLoanAmount(String ssn) {
    return db.getPerson(ssn)
        .flatMap(Person::getMortgageLoan)
        .map(Loan::getLoanAmount);
}
```

This function is now so simple that it might even be better to get rid of it and simply inline this code where appropriate. `Optional.empt()` return values here signal absence of a real value and from the application point of view this can be considered and error that could for example result in the pop error window presented to the user. However, `Optional` does not have a way to carry the error message.  Instead to do so we can use `Try` monad.  

Lets imagine that `getPeson(...)` method has following signature

```java
Person getPerson(String ssn) throws NoSuchPersonException
```

 Instead of returning `null` if person with this SSN is not present it would throw `NoSuchPersonException`. Likewise 

```java
Loan getMortgageLoan() throws NoLoanFoundException
```

Using `Try` monad function `getMortgageLoanAmount(...)` can be written like so

```java
import static xyz.devfortress.functional.pebbles.Try.Try;

Try<Double> getMortgageLoanAmount(String ssn) {
    return Try(() -> db.getPerson(ssn))
        .flatMap(person -> Try(() -> person.getMortgageLoan()))
        .map(Loan::getLoanAmount);
} 
```

This is almost same body as when we used `Optional` to implement it. The difference is that evaluation of compuation that can result in the error effect is wrapped into `Try(() -> ...)`.  This code can be simplified though

```java
Try<Double> getMortgageLoanAmount(String ssn) {
    return Try(() -> db.getPerson(ssn))
        .map(person -> person.getMortgageLoan())
        .map(Loan::getLoanAmount);
} 
```

The reason is that both methods `map(...)` in `flatMap(...)` deviate from classical monad laws that we described above. The difference is that if anything that is called in these functions throws exception it will ba called and `Try` contained `Failure` returned. This means that `map(...)` can actually affect the resulting effect. 

### Example `List<A>`

Concept expressed by the function `flatMap(...)` is particularly intuitive for the type `List<A>`. 

Let say we have a list of integers `List(1, 2)` and we want to convert it to a `List(1, 1, 2, 2)`, i.e. a list where each element appears twice. If we do

```
map(List(1, 2), λ.x ⟶ List(x, x))
```

then we will get `List(List(1, 1), List(2, 2))`, while doing

```
flatMap(List(1, 2), λ.x ⟶ List(x, x))
```

produces the desired output `List(1, 1, 2, 2)`. The sub-lists were _flattened out_. Hence the name `flatMap(...)`. 

In Java this operation is written like so

```java
List.of(1, 2).stream().map(x -> List.of(x, x).stream()).collect(Collectors.toList());
```

## HKT limit in Java

Functions that we just discussed `map(...)`, `ap(...)` and `flatMap(...)` cannot be expressed in java in common interface or class that concrete implementations would extend or inherit. The reason for that is absence of support for Higher Kinded Types in Java. Let's imagine what that would like and that will make immediately obvious why that cannot be done in Java. For example we could define a Functor like so

```java
interface Functor<T> {
    <A, B> T<B> map(Function<A, B> f);
}
```

Compiler will immediately complain about function `map(...)` returning `T<B>` with following error message

```
error: unexpected type
        <A, B> T<B> map(Function<A, B> f);
               ^
  required: class
  found:    type parameter T
  where T is a type-variable:
    T extends Object declared in interface Functor
```

If we change it like so

```java
interface Functor<A, T<A>> {
    <B> T<B> map(Function<A, B> f);
}
```

the error is on the first appearance of `T<A>`

```
error: > expected
    interface Functor<A, T<A>> {
                          ^
```

What this refers to is that type arguments in interface signature can refer only to a concrete type and not a type that is yet to be constructed, which is what that `T<A>` refers to. That is what Higher Kinded Types refer to, i.e. an ability to define some behavior on not fully defined types. And when such types becomes fully defined that happens through the type constructor. Hence in Java patterns of functors, applicatives and monads cannot be extracted into a common interface (i.e. type).

## Refrences

1. [Functional Programming with Effects by Rob Norris.](https://www.youtube.com/watch?v=30q6BkBv5MY)
2. [Algebraic Data Types in Scala](https://medium.com/@shannonbarnes_85491/algebraic-data-types-in-scala-701f3227fe91)
3. [Haskell Applicative class](https://en.wikibooks.org/wiki/Haskell/Applicative_functors#The_Applicative_class)
4. [Intro to Higher Kinded Types in Haskell](https://medium.com/@patxi/intro-to-higher-kinded-types-in-haskell-df6b719e7a69)
5. [Monad Laws](https://wiki.haskell.org/Monad_laws)