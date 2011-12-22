                       
## Wait for an Ajax Call

You can have multiple way to make your driver wait for the result of an asynchronous call.
FluentLenium provides a rich and fluent API in order to help you to handle AJAX call.
If you want to wait for at most 5 seconds until the number of element corresponding to the until criteria (here the class small) has the requested size.


```java
     await().atMost(5, TimeUnit.SECONDS).until(".small").hasSize(3);
```

Instead of hasSize, you can also use hasText("myTextValue") , hasId("myId"), hasName("myName") . isPresent() are going to check if there is at most one element on the page corresponding to the filter.

If you need to be more precise, you can also use filter on the search :

```java
     await().atMost(5, TimeUnit.SECONDS).until(".small").withText("myText").hasSize(3);
```

You can use withText("myText") but also with the same signature withName , withId
You can also use matcher :

```java
     await().atMost(5, TimeUnit.SECONDS).until(".small").withText().startsWith("start").isPresent();
```
     
Just use startsWith, notStartsWith , endsWith, notEndsWith , contains , notContains, equalTo.

If you need to filter on a custom attribute name, this syntax will help :

```java
         await().atMost(5, TimeUnit.SECONDS).until(".small").with("myAttribute").startsWith("myValue").isPresent();
```
You can also chain filter in the asynchronous api :

```java
         await().atMost(5, TimeUnit.SECONDS).until(".small").with("myAttribute").startsWith("myValue").with("a second attribute").equalTo("my@ndValue").isPresent();
```