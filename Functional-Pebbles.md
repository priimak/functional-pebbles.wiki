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
