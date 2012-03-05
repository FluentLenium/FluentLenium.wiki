Launching the first test.
Your Test Class may extend fr.javafreelance.fluentlenium.core.test.FluentTest By default, it use FirefoxWebDriver to launch all tests.
After that, all your test methods will be able to be tested into a browser.
The syntaxes offered directly by Selenium are quite a bit too verbose. FluentLenium proposes two different syntaxes to easily launch tests.
For example, it can be used if you want to go to a URI, fill a form, click a submit button and test that the title of the page has changed.

``` java
goTo("http://mywebpage/");
fill("#firstName").with("toto");
click("#create-button");
assertThat(title()).isEqualTo("Hello toto");
```

If you are more used to the JQuery Syntax, maybe something like that will be more natural for you:

``` java
goTo("http://mywebpage/");
$("#firstName").text("toto");
$("#create-button").click();
assertThat(title()).isEqualTo("Hello toto");
```

Both syntaxes are equivalent. `$` and `find` are aliases of each other.

### Basic Methods
You can use url() , title() or pageSource() to get the url, the title or the page source of the current page.
