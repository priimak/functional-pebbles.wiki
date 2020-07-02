In the examples below assume following imports
```java
import static xyz.devfortress.functional.pebbles.Try.Try;
import static xyz.devfortress.functional.pebbles.Try.Success;
import static xyz.devfortress.functional.pebbles.Try.Failure;
import static xyz.devfortress.functional.pebbles.Tuple.Tuple;
```

***
## Read env. variable as int and supply default if not present or unable to parse.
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
### Read all files in a directory and report their sizes and errors separately if unable to read
```java
List<Path> listOfFiles;
try {
    listOfFiles = Files.list(Paths.get("/home/priimak/tmp/foo")).collect(Collectors.toList());
} catch (IOException ignore) {
    listOfFiles = Collections.emptyList();
}

List<Tuple<Path, Integer>> filesData = new ArrayList<>();
List<Throwable> failures = new ArrayList<>();
for (Path file : listOfFiles) {
    try {
        filesData.add(new Tuple<>(file, Files.readAllBytes(file).length));
    } catch (Throwable error) {
        failures.add(new IOException(
            file + " - " + error.getClass().getSimpleName() + " " + error.getMessage()
        ));
    }
}
filesData.forEach(fileData -> System.out.printf("%s has size of %s bytes\n", fileData._1, fileData._2));
failures.forEach(error -> System.out.println(error.getMessage()));
```
vs
```java
Try(() -> Files.list(Paths.get("/home/priimak/tmp/foo"))) 
    .getOrElse(Stream.empty()) 
    .map(file ->
        Try(() -> Tuple(file, Files.readAllBytes(file).length))
            .recoverWith(err -> Failure(new IOException(
                file + " - " + err.getClass().getSimpleName() + " " + err.getMessage()
            )))
    ) 
    .collect(Try.partition()) 
    .forEach(
        filesResults -> filesResults.forEach(
            fileData -> System.out.printf("%s has size of %s bytes\n", fileData._1, fileData._2)
        ),
        errors -> errors.forEach(error -> System.out.println(error.getMessage()))
    );
```