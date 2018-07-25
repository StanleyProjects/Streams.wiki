## Examples
### < java 8
```java
void oldExample(Collection<String> source)
{
    List<Integer> result = new ArrayList<Integer>(source.size());
    for(String it: result)
    {
        if(it.toLowerCase().startsWith("c"))
        {
            result.add(it);
        }
    }
    System.out.println(result);
}
void streamsExample(Collection<String> source)
{
    System.out.println(Streams.from(source)
                              .filter(new Predicate<String, Integer>()
                              {
                                  public boolean test(String it)
                                  {
                                      return it.toLowerCase().startsWith("c");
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
                             .filter(it -> it.toLowerCase().startsWith("c"))
                             .collect(Collectors.toList()));
}
void streamsExample(Collection<String> source)
{
    System.out.println(Streams.from(source)
                              .filter(it -> it.toLowerCase().startsWith("c"))
                              .list());
}
```