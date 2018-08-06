## Examples
### < java 8
```java
void oldExample(List<String> source)
{
    String first;
    String last;
    if(source.isEmpty())
    {
        first = null;
        last = null;
    }
    else if(source.size() == 1)
    {
        first = source.get(0);
        last = source.get(0);
    }
    else
    {
        Collections.sort(source);
        first = source.get(0);
        last = source.get(source.size() - 1);
    }
    System.out.println("First object is \"" + first + "\"" +
        " and last object is \"" + last + "\"" +
        " in alphabetic order");
}
```

```java
void streamsExample(List<String> source)
{
    Stream<String> stream = Streams.from(source);
    Comparator<String> comparator = new Comparator<String>()
    {
        public int compare(String o1, String o2)
        {
            return o1.compareTo(o2);
        }
    };
    System.out.println("First object is \"" + stream.first(comparator) + "\"" +
        " and last object is \"" + stream.last(comparator) + "\"" +
        " in alphabetic order");
}
```
### java 8+
```java
void java8Example(List<String> source)
{
    System.out.println("First object is \"" + source.stream().min(String::compareTo).get() + "\"" +
        " and last object is \"" + source.stream().max(String::compareTo).get() + "\"" +
        " in alphabetic order");
}
```

```java
void streamsExample(List<String> source)
{
    Stream<String> stream = Streams.from(source);
    System.out.println("First object is \"" + stream.first(String::compareTo) + "\"" +
        " and last object is \"" + stream.last(String::compareTo) + "\"" +
        " in alphabetic order");
}
```