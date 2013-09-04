To add FluentLenium to your project, just add the following dependency into your pom.xml :

```xml 
    <dependency>
        <groupId>org.fluentlenium</groupId>
        <artifactId>fluentlenium-core</artifactId>
        <version>0.9.0</version>
        <scope>test</scope>
    </dependency>
```
By default, FluentLenium provides a jUnit adapter.  
If you need the fest-assert dependency to improve the legibility of your test code :

```xml 
    <dependency>
        <groupId>org.fluentlenium</groupId>
        <artifactId>fluentlenium-festassert</artifactId>
        <version>0.9.0</version>
        <scope>test</scope>
    </dependency>
```

An adapter has also been built for using FluentLenium with TestNG :  
```xml 
    <dependency>
        <groupId>org.fluentlenium</groupId>
        <artifactId>fluentlenium-testng</artifactId>
        <version>0.9.0</version>
        <scope>test</scope>
    </dependency>
```

Just extend `org.fluentlenium.adapter.FluentTestNg` instead of `org.fluentlenium.adapter.FluentTest`.