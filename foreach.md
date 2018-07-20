## Examples
### < java 8
```java
<T> void oldExample(Collection<T> collection)
{
    for(T it: collection)
    {
        System.out.println("n: " + it);
    }
}

<T> void streamsExample(Collection<T> collection)
{
    Streams.from(collection)
           .foreach(new Consumer<T>()
           {
               public void accept(T it)
               {
                   System.out.println("n: " + it);
               }
           });
}
```
### java 8+
```java
void java8Example(Collection<?> collection)
{
    collection.forEach(it -> System.out.println("n: " + it));
}
void streamsExample(Collection<?> collection)
{
    Streams.from(collection)
           .foreach(it -> System.out.println("n: " + it));
}
```