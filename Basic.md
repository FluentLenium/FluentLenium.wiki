Launching the first test.
Your Test Class may extend fr.javafreelance.fluentlenium.core.test.FluentTest By default, it use FirefoxWebDriver to launch all tests.
After that, all your test methods will be able to be tested into a browser.
The syntaxes offers directly by Selenium are quite a bit too verbose. FluentLenium proposes two differents syntaxes to easily launch tests.
For examples, if you want to go to an adresse, fill a form and click to a button to submit and tests that the title of the page have changed

``` java
goTo("http://mywebpage/");
fill("#firstName").with("toto");
click("#create-button");
assertThat(title()).isEqualTo("Hello toto");
```

If you are more convenient to the JQuery Syntax, maybe something like that will be more natural for you:

``` java
goTo("http://mywebpage/");
$("#firstName").text("toto");
$("#create-button").click();
assertThat(title()).isEqualTo("Hello toto");</code></pre>
```

Both syntax are equivalent. $ or find methods are aliases.

### Basic Methods
You can use url() , title() or pageSource() to get the url, the title or the page source of the current page.
