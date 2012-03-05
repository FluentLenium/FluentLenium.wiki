## Page Object pattern
Because a Selenium test can easily become a mess, Page Object Pattern is a recommended Pattern when writing automated integration test.
Page Pattern will enclose all the plumbing, which make tests a lot easier to read and to maintain.

Try to construct your Page thinking that it is better if you offer services from your page rather that just the internals of the page.
A Page Object can modelize the whole page or just a part of it.

To construct a Page, you have to extend the fr.javafreelance.fluentlenium.core.FluentPage class.
In most of the cases, you have to define the url of the page by overriding the getUrl method.
In that way, you can use the goTo(myPage) method in your test.

To control that you are in the right page, not only the url [accessible in your test via the void url() method] can be needed.
Redefine the isAt method to list all the assertions you have to make in order to be sure that you are on the right page.
For example, if I choose that the title will be sufficient to know if I'm on the right page :

```java
        @Override
        public void isAt() {
            assertThat(title()).contains("Selenium");
        }
```

Create your own methods to easily fill forms, go to the next page or anything else that can be needed in your test.

For example :

```java
public class LoginPage extends FluentPage {
    public String getUrl() {
        return "myCustomUrl";
    }
    public void isAt() {
        assertThat(title()).isEqualTo("MyTitle");
    }
    public void fillAndSubmitForm(String... paramsOrdered) {
        fill("input").with(paramsOrdered);
        click("#create-button");
    }
}
```

And the corresponding test :

```java
public void checkLoginFailed() {
goTo(loginPage);
loginPage.fillAndSubmitLoginForm("login","wrongPass");
loginPage.isAt();
}
```

Or if you have the fest assert module (just make a static import org.fest.assertions.fluentlenium.FluentLeniumAssertions.assertThat)

```java
    public void checkLoginFailed() {
     goTo(loginPage);
     loginPage.fillAndSubmitLoginForm("login","wrongPass");
      assertThat(find(".error")).hasSize(1);
      assertThat(loginPage).isAt();
    }
```

###Page usage
You can use the annotation @Page to define your page easily.

For example :

```java
 public class AnnotationInitialization extends FluentTest {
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
```

You can also use the factory method createPage

```java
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
```

In a page, all FluentWebElement are automatically searched by name or id. For example, if you declare a FluentWebElement named createButton, it will look into the page for an element with id or name being createButton. All elements are proxified which means that the search is actually done when you try to access the element.

```java
public class LoginPage extends FluentPage {
   FluentWebElement createButton;
   public String getUrl() {
       return "myCustomUrl";
   }
   public void isAt() {
       assertThat(title()).isEqualTo("MyTitle");
   }
   public void fillAndSubmitForm(String... paramsOrdered) {
       fill("input").with(paramsOrdered);
       createButton.click();
   }
}
```