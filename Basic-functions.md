## foreach
### < java8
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
- foreach
- map
- filter
- order