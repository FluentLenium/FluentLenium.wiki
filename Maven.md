
To add FluentLenium to your project, just add the following dependency into your pom.xml :
<pre><code>
&lt;dependencies&gt;
    ...
    &lt;dependency&gt;
        &lt;groupId&gt;fr.javafreelance.fluentlenium&lt;/groupId&gt;
        &lt;artifactId&gt;fluentlenium&lt;/artifactId&gt;
        &lt;version&gt;0.5.1&lt;/version&gt;
    &lt;/dependency&gt;
    ...
&lt;/dependencies&gt;
 </code></pre>

This dependency include the core of the framework and a fest-assert tool. If you don't need the fest-assert tool, you can grab only the core :
 <pre><code>
 &lt;dependencies&gt;
     ...
     &lt;dependency&gt;
         &lt;groupId&gt;fr.javafreelance.fluentlenium&lt;/groupId&gt;
         &lt;artifactId&gt;fluentlenium-core&lt;/artifactId&gt;
         &lt;version&gt;0.5.1&lt;/version&gt;
     &lt;/dependency&gt;
     ...
 &lt;/dependencies&gt;

</code></pre>