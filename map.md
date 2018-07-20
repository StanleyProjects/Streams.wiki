## Examples
### < java 8
```java
void oldExample(Collection<String> source)
{
    List<Integer> dist = new ArrayList<Integer>(source.size());
    for(String it: source)
    {
        dist.add(it.length());
    }
    System.out.println(dist);
}
void streamsExample(Collection<String> source)
{
    System.out.println(Streams.from(source)
                              .map(new Function<String, Integer>()
                              {
                                  public Integer apply(String it)
                                  {
                                      return it.length();
                                  }
                              })
                              .list());
}
```
### java 8+
```java
void java8Example(Collection<String> source)
{
    System.out.println(source.stream()
                             .map(String::length)
                             .collect(Collectors.toList()));
}
void streamsExample(Collection<String> source)
{
    System.out.println(Streams.from(source)
                              .map(String::length)
                              .list());
}
```