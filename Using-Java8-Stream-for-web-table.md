1. Demo page: https://the-internet.herokuapp.com/tables
2. Using lombok to create a model Person like :
```
@Data
public class Person {
    private final String lastName;
    private final String firstName;
    private final String email;
    private final float due;
    private final String website;

    public boolean edit(){
return true;
    }

    public void delete() {

    }
}
```
Create Table class page:
```
public class TablePage extends BasePage {

    public Optional<Person> getPerson(BinaryOperator<Person> reductionPerson){
        return getAll("#table1 > tbody > tr")
                .map(this::toPerson)
                .filter(Person::edit)
                .reduce(reductionPerson);
    }

    private Person toPerson(Element element){
        val firstName =  element.select("td").get(0).text();
        val lastName =  element.select("td").get(1).text();
        val email =  element.select("td").get(2).text();
        val due = element.select("td").get(3).text().replace("$","");
        val website = element.select("td").get(4).text();
        return new Person(firstName,lastName,email,Float.parseFloat(due),website);
    }
}
```

And test cases:
```
    @Test
    public static void getPersonWhoHasMaxOfDue(){
        Optional<Person> actualPersons = open(TablePage.class).getPerson(max(Person::getDue));

        assertThat(actualPersons)
                .isNotEmpty()
                .map(Person::getFirstName)
                .hasValue("Jason");
    }

    @Test
    void getPersonWhoHasMinOffDue(){
        Optional<Person> actualPersons = open(TablePage.class).getPerson(min(Person::getDue));
        assertThat(actualPersons)
                .isNotEmpty()
                .map(Person::getFirstName)
                .hasValue("John");
    }

```

Supports class
```
import static driver.WebDriverProvider.getDriver;
import static supports.Configuration.CoreConstants.WAIT_TIMEOUT;
import static supports.WaitCondition.enabled;
import static supports.WaitCondition.visible;

public class BasePage implements Page {
    private final WebDriver driver;
    private final WebDriverWait wait;


    public BasePage() {
        this.driver = getDriver();
        this.wait = new WebDriverWait(this.driver,WAIT_TIMEOUT);
    }

    private WebElement waitFor(By locator, WaitCondition condition){
        return wait.until(condition.getType().apply(locator));
    }

    public void click(By locator){
        waitFor(locator,enabled).click();
    }

    public void fill(By locator, CharSequence withText){
        waitFor(locator,visible).clear();
        waitFor(locator,visible).sendKeys(withText);
    }

    protected StreamEx<Element> getAll(final String selector) {
        return StreamEx.of(getPageSource().select(selector).iterator());
    }

    protected Document getPageSource() {
        return Try.of(() -> Jsoup.parse(driver.getPageSource()))
                .getOrElseThrow(ex -> new IllegalStateException("Unable to parse page source!", ex));
    }

    protected Option<String> textOf(final Element rootElement, final String selector) {
        return Option.of(rootElement.select(selector))
                .map(Elements::first)
                .filter(Objects::nonNull)
                .map(Element::text);
    }

    protected MonetaryAmount priceOf(final Element rootElement, final String selector) {
        return textOf(rootElement, selector)
                .map(MoneyUtils::moneyOf)
                .getOrElse(MoneyUtils::zeroAmount);
    }

    protected double discountOf(final Element rootElement, final String selector, final Predicate<String> condition) {
        return textOf(rootElement, selector)
                .filter(condition)
                .map(MoneyUtils::discountOf)
                .getOrElse(MoneyUtils::zeroDiscount);
    }

    @Override
    public void navigateTo(final String url) {
        Try.run(() -> driver.get(url)).onFailure(ex -> {
            throw new IllegalArgumentException("Unable to open " + url, ex);
        });
    }
}

```

```

public interface Page {

    default void openPage() {
        this.navigateTo(this.getPageUrl());
    }

    default String getPageUrl() {
        return SITE_URL;
    }

    void navigateTo(String url);


}

```
