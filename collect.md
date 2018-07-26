## Examples
### < java 8
```java
void oldExample(Collection<Integer> source)
{
    int sum = 0;
    for(int it: source)
    {
        sum += it;
    }
    System.out.println("Sum: " + sum);
}
void streamsExample(Collection<Integer> source)
{
    System.out.println("Sum: " + Streams.from(source).turn(new AtomicInteger(), new BiConsumer<AtomicInteger, Integer>()
    {
        public void accept(AtomicInteger r, Integer it)
        {
            r.getAndAdd(it);
        }
    }).intValue());
}
```
### java 8+
```java
void java8Example(Collection<Integer> source)
{
    System.out.println("Sum: " + source.stream()
                                       .collect(AtomicInteger::new,
                                           AtomicInteger::getAndAdd,
                                           (left, right) -> left.getAndAdd(right.intValue()))
                                       .intValue());
}
void streamsExample(Collection<Integer> source)
{
    System.out.println("Sum: " + Streams.from(source)
                                        .turn(new AtomicInteger(), AtomicInteger::getAndAdd)
                                        .intValue());
}
```

or with custom collectors
### < java 8
```java
<T> void streamsExample(Collection<T> source)
{
    System.out.println(Streams.from(source).turn(To.<T>list()));
}
```
### java 8+
```java
void java8Example(Collection<?> source)
{
    System.out.println(source.stream()
                             .collect(Collectors.toList()));
}
void streamsExample(Collection<?> source)
{
    System.out.println(Streams.from(source)
                              .turn(To.list()));
}
```