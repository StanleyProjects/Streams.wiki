## Examples

### < java 8
```java
void oldExample(int from, int count)
{
    int[] result = new int[count];
    for(int i=0; i<result.length; i++) result[i] = from + i;
    System.out.println("Range from " +from+ " count " +count+ ": " + Arrays.toString(result));
}
```
```java
void streamsExample(int from, int count)
{
    System.out.println("Range from " +from+ " count " +count+ ": " + Streams.range(from, count).turn(To.<Integer>list()));
}
```

### java 8 +
```java
void java8Example(int from, int count)
{
    System.out.println("Range from " +from+ " count " +count+ ": " + Arrays.toString(IntStream.range(from, from+count).toArray()));
}
```
```java
void streamsExample(int from, int count)
{
    System.out.println("Range from " +from+ " count " +count+ ": " + Streams.range(from, count).turn(To.list()));
}
```