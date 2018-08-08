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