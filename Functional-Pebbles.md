In the examples below assume following imports
```java
import static xyz.devfortress.functional.pebbles.Try.Try;
import static xyz.devfortress.functional.pebbles.Try.Success;
import static xyz.devfortress.functional.pebbles.Try.Failure;
```

***
## Read env. variable as int and supply default is not present or unable to parse.
```java
String numThreadsEnv = System.getenv("NUM_THREADS");
int numThreads;
try {
    numThreads = Integer.parseInt(numThreadsEnv);
} catch (NumberFormatException ex) {
    numThreads = 10;
}
```
vs
```java
int numThreads = Try(() -> System.getenv("NUM_THREADS"))
    .map(Integer::parseInt)
    .getOrElse(10);
```

***
## Convert list of Strings into integers some of which are decimal and some hex 
Thus input could be an array like so
`List<String> numbers = Arrays.asList("7", "a", "7a")`
```java
List<Integer> result = numbers.stream().flatMap(num -> {
    try {
        return Stream.of(Integer.parseInt(num));
    } catch (NumberFormatException ex) {
        try {
            return Stream.of(Integer.parseInt(num, 16));
        } catch (NumberFormatException ignore) {
            return Stream.empty();
        }
    }
}).collect(Collectors.toList());
```
vs
```java
List<Integer> result = numbers.stream()
    .map(num ->                                                 
        Try(() -> Integer.parseInt(num)).recover($ -> Integer.parseInt(num, 16))
    )                                   
    .flatMap(num -> num.toOptional().stream())
    .collect(Collectors.toList());
```