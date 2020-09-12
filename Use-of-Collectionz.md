In all examples below assume following imports
```java
import static xyz.devfortress.functional.pebbles.Collectionz.zipWithIndex;
```

## Given a list of strings extract lists of strings at odd and even indexes
```java
List<String> strings = Arrays.asList("a", "b", "c", "d", "e", "f");

List<String> evenStrings = new ArrayList<>();
for (int i = 0; i < strings.size(); i++) {
    if (i % 2 == 0) {
        evenStrings.add(strings.get(i));
    }
}

List<String> oddStrings = new ArrayList<>();
for (int i = 0; i < strings.size(); i++) {
    if (i % 2 != 0) {
        evenStrings.add(strings.get(i));
    }
}
```
vs
```java
List<String> strings = Arrays.asList("a", "b", "c", "d", "e", "f");

List<String> evenStrings = zipWithIndex(strings) 🅐
    .filter(ei -> ei._2 % 2 == 0) 🅑
    .map(Tuple::left) 🅒
    .collect(Collectors.toList()); 🅓

List<String> oddStrings = zipWithIndex(strings)
    .filter(ei -> ei._2 % 2 != 0)
    .map(Tuple::left)
    .collect(Collectors.toList());
```