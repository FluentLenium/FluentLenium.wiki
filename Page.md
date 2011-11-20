## Page Object pattern
Because Selenium test can easily become a mess, Page Object Pattern are a recommanded Pattern when writing automatised integration test.
Page Pattern will inclosing all the pumbling, which make tests a lot easier to read and to maintain.

Try to construct your Page thinking that it is better if you offert services from your page rather that just the internals of the page.
A Page Object can modelized the whole page or just a part of it.

To construct a Page, it have to extends fr.javafreelance.fluentlenium.core.FluentPage.
In most of the cases, you have to defined the url of the page with overriding the getUrl methods.
In that way, you can go in your test to that page with goTo(myPage)

To control that you are in the good page, not only the url [accessible in your test via the void url() method] can be needed.
Redefined the isAt methods to list all the assertions you have to make in order to be sure that you are in the good pages.
For exemple, if I choose that the title will be sufficient to know if I'm in the page :

<pre><code>
        @Override
        public void isAt() {
            assertThat($("title").first().getText()).contains("Selenium");
        }
</code></pre>

Create you owm methods to easily fill form, go to a next page or what else can be needed in your test.

For exemple :
<pre><code>
public class LoginPage extends FluentPage {
    public String getUrl() {
        return "myCustomUrl";
    }
    public void isAt() {
        assertThat($("title").first().getText()).isEqualTo("MyTitle");
    }
    public void fillAndSubmitForm(String... paramsOrdered) {
        fill("input").with(paramsOrdered);
        $("#create-button").click();
    }
}
</code></pre>

And the corresponding test :
<pre><code>
public void checkLoginFailed() {
 goTo(loginPage);
 loginPage.fillAndSubmitLoginForm("login","wrongPass");
 loginPage.isAt();
}
</code></pre>
   Or if you have the fest assert module (just made a static import org.fest.assertions.fluentlenium.FluentLeniumAssertions.assertThat)

    <pre><code>
    public void checkLoginFailed() {
     goTo(loginPage);
     loginPage.fillAndSubmitLoginForm("login","wrongPass");
      assertThat($(".error")).hasSize(1);
      assertThat(loginPage).isAt();
    }
    </code></pre>

###Page usage
You can use the annotation @Page to define your page easily.

For example :
<pre><code>public class AnnotationInitialization extends FluentTest {
    public WebDriver webDriver = new HtmlUnitDriver();

    @Page
    public TestPage2 page2;


    @Test
    public void test_no_exception() {
        goTo(page2);
        //put your assertions here
    }


    @Override
    public WebDriver getDefaultDriver() {
        return webDriver;
    }

}
</code></pre>

You can also used the factory createPage
<pre><code>
    public class BeforeInitialization extends FluentTest {
        public WebDriver webDriver = new HtmlUnitDriver();
        public TestPage2 page;

         @Before
         public void beforeTest() {
              page  = createPage(TestPage2.class);
         }
        @Test
        public void test_no_exception() {
            page.go();
        }


        @Override
        public WebDriver getDefaultDriver() {
            return webDriver;
        }

    }
</pre></code>
