Welcome to the FluentLenium wiki!

FluentLenium is built in top of Selenium Web Driver. It provides a simple syntax to construct easily interface test. 

Just began to import the project via [Maven](wiki/maven)

## Basic

Your Test Class may extend fr.javafreelance.fluentlenium.core.test.FluentTest By default, it use FirefoxWebDriver to launch all tests.
After that, all your test methods will be able to be tested into a browser.
The syntaxes offers directly by Selenium are quite a bit too verbose. FluentLenium proposes two differents syntaxes to easily launch tests.
For examples, if you want to go to an adresse, fill a form and click to a button to submit and tests that the title of the page have changed
<pre><code>
goTo("http://mywebpage/");
fill("#firstName").with("toto");
click("#create-button");
assertThat(title()).isEqualTo("Hello toto");
</code></pre>



You can also use the [Page Object Pattern](wiki/Page) to use more fluent and maintenable test.


