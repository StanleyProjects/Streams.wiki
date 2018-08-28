## Examples

Print string without `p`, `r`, `s` characters
### < java 8
```java
void oldExample(String string)
{
    List<Character> characters = new ArrayList<Character>();
    for(char it: string.toCharArray()) if(it != 'p' && it != 'r' && it != 's') characters.add(it);
    char[] result = new char[characters.size()];
    for(int i=0; i< characters.size(); i++) result[i] = characters.get(i);
    System.out.println("Without 'p', 'r', 's' characters: " + String.valueOf(result));
}
```
```java
void streamsExample(String string)
{
    System.out.println("Without 'p', 'r', 's' characters: " + Streams.from(string).filter(new Function<Character, Boolean>()
    {
        public Boolean apply(Character it)
        {
            return it != 'p' && it != 'r' && it != 's';
        }
    }).turn(To.string).toString());
}
```


### java 8+
```java
void java8Example(String string)
{
    System.out.println("Without 'p', 'r', 's' characters: " + string.chars()
                                                                    .mapToObj(i -> (char)i)
                                                                    .filter(it -> it != 'p' && it != 'r' && it != 's')
                                                                    .collect(StringBuilder::new, StringBuilder::append, StringBuilder::append)
                                                                    .toString());
}
```
```java
void streamsExample(String string)
{
    System.out.println("Without 'p', 'r', 's' characters: " + Streams.from(string)
                                                                     .filter(it -> it != 'p' && it != 'r' && it != 's')
                                                                     .turn(To.string)
                                                                     .toString());
}
```