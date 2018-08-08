Collect data into an object with [custom collectors](https://github.com/StanleyProjects/Streams/wiki/Collect-with-custom-collectors) or with static collectors

### < java 8
```java
<T> void streamsExample(Collection<String> source)
{
    System.out.println("List<String> = "
        + Streams.from(source).turn(To.<String>list()));
    System.out.println("Map<String, List<String>> = "
        + Streams.from(source).turn(To.group(new Function<String, String>() {
            public String apply(String it) {
                return it.substring(0, 1);
            }
        })));
}
```
### java 8+
```java
void java8Example(Collection<String> source)
{
    System.out.println("List<String> = "
        + source.stream().collect(Collectors.toList()));
    System.out.println("Map<String, List<String>> = "
        + source.stream().collect(Collectors.groupingBy(it -> it.substring(0, 1)));
}
void streamsExample(Collection<String> source)
{
    System.out.println("List<String> = "
        + Streams.from(source).turn(To.list()));
    System.out.println("Map<String, List<String>> = "
        + Streams.from(source).turn(To.group(it -> it.substring(0, 1))));
}
```