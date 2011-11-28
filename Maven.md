To add FluentLenium to your project, just add the following dependency into your pom.xml :

```
<dependencies>
    ...
    <dependency>
        <groupId>fr.javafreelance.fluentlenium</groupId>
        <artifactId>fluentlenium</artifactId>
        <version>0.5.1</version>
        <scope>test</scope>   
    </dependency>
    ...
</dependencies>
```

This dependency include the core of the framework and a fest-assert tool. If you don't need the fest-assert tool, you can grab only the core :

```
 <dependencies>
     ...
     <dependency>
         <groupId>fr.javafreelance.fluentlenium</groupId>
         <artifactId>fluentlenium-core</artifactId>
         <version>0.5.1</version>
        <scope>test</scope>
     </dependency>
     ...
 </dependencies>
```