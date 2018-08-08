## Examples
Find the first words of each group in alphabetical order
### < java 8
```java
void oldExample(List<String> source)
{
    Map<String, List<String>> groups = new HashMap<String, List<String>>();
    for(String it: source)
    {
        String key = it.substring(0, 1);
        List<String> list = groups.get(key);
        if(list == null) list = new ArrayList<String>();
        list.add(it);
        groups.put(key, list);
    }
    List<String> best = new ArrayList<String>();
    for(String key: groups.keySet())
    {
        List<String> group = groups.get(key);
        Collections.sort(group);
        best.add(group.get(0));
    }
    Collections.sort(best);
    System.out.println("List of the best: " + best);
}
```

```java
void streamsExample(List<String> source)
{
    List<String> best = Streams.from(source)
                               .group(new Function<String, String>()
                               {
                                   public String apply(String it)
                                   {
                                       return it.substring(0, 1);
                                   }
                               })
                               .map(new Function<Pair<String,Stream<String>>, String>()
                               {
                                   public String apply(Pair<String, Stream<String>> it)
                                   {
                                       return it.second.first(new Comparator<String>()
                                       {
                                           public int compare(String o1, String o2)
                                           {
                                               return o1.compareTo(o2);
                                           }
                                       });
                                   }
                               }).turn(To.<String>list());
    Collections.sort(best);
    System.out.println("List of the best: " + best);
}
```
### java 8+
```java
void java8Example(List<String> source)
{
    Map<String, List<String>> groups = source.stream()
                                             .collect(Collectors.groupingBy(it -> it.substring(0, 1)));
    System.out.println("List of the best: " + groups.keySet()
                                                    .stream()
                                                    .map(key -> groups.get(key)
                                                                      .stream()
                                                                      .min(String::compareTo)
                                                                      .get())
                                                    .sorted()
                                                    .collect(Collectors.toList()));
}
```

```java
void streamsExample(List<String> source)
{
    List<String> best = Streams.from(source)
                               .group(it -> it.substring(0, 1))
                               .map(it -> it.second.first(String::compareTo))
                               .turn(To.list());
    Collections.sort(best);
    System.out.println("List of the best: " + best);
}
```