Welcome to the FluentLenium wiki!

FluentLenium is built in top of Selenium Web Driver. It provides a simple syntax to construct easily interface test. 

Just began to import the project via [Maven](wiki/maven)

## Basic

Your Test Class may extend fr.javafreelance.fluentlenium.core.test.FluentTest By default, it use FirefoxWebDriver to launch all tests.
After that, all your test methods will be able to be tested into a browser.
The syntaxes offers directly by Selenium are quite a bit too verbose. FluentLenium proposes two differents syntaxes to easily launch tests.
For example, if you want to go to an adresse, fill a form and click to a button to submit and tests that the title of the page have changed

<pre><code>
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

</code></pre>



You can also use the [Page Object Pattern](wiki/Page) to use more fluent and maintenable test.


