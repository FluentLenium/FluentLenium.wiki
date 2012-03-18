Welcome to the FluentLenium wiki!

FluentLenium is built on top of Selenium Web Driver. It provides a simple syntax to easily construct interface test. 

Just begin by importing the project via [Maven](wiki/maven)

## Basic

Your Test Class may extend fr.javafreelance.fluentlenium.core.test.FluentTest. By default, it uses FirefoxWebDriver to launch all tests.
After that, all your test methods will be able to be tested into a browser.
The syntaxes directly offered by Selenium are quite a bit too verbose. FluentLenium proposes two different syntaxes to easily launch tests.
For example, it can be used if you want to go to a URI, fill a form, click a submit button and test that the title of the page has changed.

``` java
import fr.javafreelance.fluentlenium.core.test.FluentTest;
import org.junit.Test;

import static org.fest.assertions.Assertions.assertThat;
import static org.junit.Assert.assertTrue;

public class BingTest extends FluentTest {
    @Test
    public void title_of_bing_should_contain_search_query_name_using_festassert() {
        goTo("http://www.bing.com");
        fill("#sb_form_q").with("FluentLenium");
        submit("#sb_form_go");
        assertThat(title()).contains("FluentLenium");
    }
}
```


You can also use the [Page Object Pattern](wiki/Page-Object-Pattern) to produce more fluent and maintainable test.


