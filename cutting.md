## Examples
### < java 8
cut from start index (include) to end index (exclude)
```java
void oldCutExample(Collection<Integer> source)
{
    List<Integer> copy = new ArrayList<Integer>(source);
    int start = 3;
    int end = 7;
    int s = start < 0 ? 0 : start;
    int e = end > copy.size() ? copy.size() : end;
    int[] result = new int[s >= copy.size() ? 0 : end < 0 ? 0 : e-s];
    Collections.sort(copy);
    for(int i=s; i<e; i++)
    {
        result[i-s] = copy.get(i);
    }
    System.out.println("Result from " +start+ " to " + end + ": " + Arrays.toString(result));
}
```
cut `n` elements from `0`
```java
void oldTailExample(Collection<String> source)
{
    List<String> copy = new ArrayList<String>(source);
    int count = 4;
    int e = count > copy.size() ? copy.size() : count;
    String[] tail = new String[e];
    Collections.sort(copy);
    for(int i=0; i<e; i++)
    {
        tail[i] = copy.get(i);
    }
    System.out.println("Tail with " + count + " count: " + Arrays.toString(tail));
}
```
cut `n` elements from `size-n`
```java
void oldHeadExample(Collection<String> source)
{
    List<String> copy = new ArrayList<String>(source);
    int count = 4;
    int e = count > copy.size() ? copy.size() : count;
    String[] head = new String[e];
    Collections.sort(copy);
    for(int i=copy.size()-s; i<copy.size(); i++)
    {
        head[i-(copy.size()-s)] = copy.get(i);
    }
    System.out.println("Head with " + count + " count: " + Arrays.toString(head));
}
```

```java
void streamsExample(Collection<Integer> source)
{
    int start = 3;
    int end = 7;
    System.out.println("Result from " +start+ " to " + end + ": " + Streams.from(source).cut(new Comparator<Integer>()
    {
        public int compare(Integer o1, Integer o2)
        {
            return o1 < o2 ? -1 : o1 > o2 ? 1 : 0;
        }
    }, start, end).turn(To.<Integer>list()));
    int count = 4;
    System.out.println("Tail with " + count + " count: " + Streams.from(source).tail(new Comparator<Integer>()
    {
        public int compare(Integer o1, Integer o2)
        {
            return o1 < o2 ? -1 : o1 > o2 ? 1 : 0;
        }
    }, count).turn(To.<Integer>list()));
    System.out.println("Head with " + count + " count: " + Streams.from(source).head(new Comparator<Integer>()
    {
        public int compare(Integer o1, Integer o2)
        {
            return o1 < o2 ? -1 : o1 > o2 ? 1 : 0;
        }
    }, count).turn(To.<Integer>list()));
}
```
### java 8+
```java
void java8Example(Collection<Integer> source)
{
    int start = 3;
    int end = 7;

    System.out.println("Result from " +start+ " to " + end + ": "
        + source.stream()
                .sorted(Integer::compareTo)
                .collect(Collectors.toList())
                .subList(start, end));


    int count = 4;

    System.out.println("Tail with " + count + " count: "
        + source.stream()
                .sorted(Integer::compareTo)
                .limit(count)
                .collect(Collectors.toList()));

    System.out.println("Head with " + count + " count: "
        + source.stream()
                .sorted(Integer::compareTo)
                .collect(Collectors.toList())
                .subList(source.size()-count, source.size()));
}
void streamsExample(Collection<Integer> source)
{
    int start = 3;
    int end = 7;

    System.out.println("Result from " +start+ " to " + end + ": "
        + Streams.from(source)
                 .cut(Integer::compareTo, start, end)
                 .turn(To.list()));


    int count = 4;

    System.out.println("Tail with " + count + " count: "
        + Streams.from(source)
                 .tail(Integer::compareTo, count)
                 .turn(To.list()));

    System.out.println("Head with " + count + " count: "
        + Streams.from(source)
                 .head(Integer::compareTo, count)
                 .turn(To.list()));
}
```