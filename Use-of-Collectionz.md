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

🅐 Given a list of Strings returns steam of Tuples. Where first element of the tuple is a value from the input list and second element is index starting from 0.

🅑 Allow only elements/tuples `ei` in the stream if second element of each tuple is divisible by 2, i.e allow only even elements.

🅒 Extract first (a.k.a left) element of each tuple that went past filter.

🅓 Collect all string elements from the original list that are at even position in the list int a list.

Similar operation is repeated below except we a filtering/allowing only odd elements.