###  Selector
#### Default Selector
You can use CSS1, CSS2 and CSS3 selector with the same restrictions as in Selenium.

If you want to find the list of elements which have
- the id "title" : find("#title")
- the class name "small" : find(".small")
- the tag name "input" : find("input")

You are free to use most of the CSS3 syntax, wich means that
find("input[class=rightForm]")
will return the list of all input elements which have the class rightForm

#### Custom filter
But what if you want all the input that have a text equals to "Sam" ?
You can use filters to allow that kind of search. For example :

```java
     find(".small",withName("foo"))
     find(".small",withId("idOne"))
     find(".small",withText("This field is mandatory."))
```

You can also chained filters :
find(".small",withName("foo"),withId("id1")) will return all the elements matching the 3 criterias : - class .small ,id id1 and name foo.

If you want others precisions that just the css selector, just use our filters features.
For now, you have 6 differents filters :
- contains
- notContains
- startsWith
- notStartsWith
- endsWith
- notEndsWith

For each of them, you can choose to use a css selector :

```java
find(".small", withName().notContains("name")
find(".small", withId().notStartsWith("id")
find(".small", withText().endsWith("Female"))
```

Or to be more precise, you can choose to use a regexp :

```java
     find(".small", withName().contains(regex("na?me[0-9]*"))
     find(".small", withName().notStartsWith(regex("na?me[0-9]*"))
```

Contains, startsWith and endsWith with a regexp pattern are looking for a subsect of the pattern.

Of course, if you are a regexp jedi, that's not needed !

More will come soon to filter to create a complete search tool (containsWord, able to choose if you want to ignore case ...)

###Static imports

If you need to do some filtering :

```java
import static fr.javafreelance.fluentlenium.core.filter.FilterConstructor.*;
```

### N-th
If you want the first elements that matchs your criteria, just use :

```java
findFirst(myCssSelector) or find(myCssSelector).first()
```

If you want the element at the given position :

```java
find(myCssSelector,2)
```

Of course, you can use both position filter and custom filter :

```java
find(myCssSelector,2,withName("foo"))
```


#### Find on children
     You can also chained the find call :
     find(myCssSelector).find("input") will return all the web element input into the css selector tree.
     You can add more indication :

```java
     find(myCssSelector,2,withName("foo")).find("input",withName("bar"))
     or find(myCssSelector,2,withName("foo")).findFirst("input",withName("bar"))
```
