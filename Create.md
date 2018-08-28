- collection

```java
Streams.from(Arrays.asList("Cat", "Dog", "Penguin", "Platypus", "Camel", "Goat", "Lion", "Turtle", "Crab"));
```

- map

```java
Map<String, Integer> map = new HashMap<String, Integer>();
map.put("one", 1);
map.put("two", 2);
map.put("three", 3);
Streams.from(map);
```

- array

```java
String[] array = new String[3];
array[0] = "one";
array[1] = "two";
array[2] = "three";
Streams.from(array);
```

- string ([details](https://github.com/StanleyProjects/Streams/wiki/Create-from-string))

```java
Streams.from("my super string");
```

- one element or varargs

```java
Streams.of(1);
Streams.of(1, 2, 3, 4, 5);
```

- range ([details](https://github.com/StanleyProjects/Streams/wiki/Create-from-range))

```java
Streams.range(10);
Streams.range(5, 10);
```

- empty

```java
Streams.empty();
```