```
/**
 * <table>
 *     <thead>
 *         <tr>
 *             <th></th>
 *         </tr>
 *     </thead>
 *     <tbody>
 *         <tr>
 *             <td></td>
 *             <td></td>
 *             <td></td>
 *             <td></td>
 *             <td></td>
 *             <td></td>
 *         </tr>
 *         <tr>
 *  *             <td></td>
 *  *             <td></td>
 *  *             <td></td>
 *  *             <td></td>
 *  *             <td></td>
 *  *             <td></td>
 *  *         </tr>
 *  ..
 *     </tbody>
 * </table>
 * number of columns = //table/thead/tr/th
 * number of rows = //table/tbody/tr
 * one collum = //table/tbody/tr/td[index]
 * one row = //table/tbody/tr[inde]/td
 * all cells = //table/tbody/tr/td
 * a cell = //table/tbody/tr[row_index]/td[col_index]
 * a table = Array[row][column]
 * table[i][j]
 */
```

## 1. Demo page: https://the-internet.herokuapp.com/tables
## 2. Using lombok to create a model Person like :
```
@Data
public class Person {
    private final String lastName;
    private final String firstName;
    private final String email;
    private final float due;
    private final String website;

/**
Constructors and Getters Setters
**/
}
```

## 3. Create Table Test class like:
```
public class TableTest {

    @Test
    void getPersonWhoHasMaxOfDue() {
        WebDriver driver = new ChromeDriver();
        driver.get("https://the-internet.herokuapp.com/tables");
        List<WebElement> rows = driver.findElements(By.xpath("//table[@id='table1']/tbody/tr"));

        List<Person> persons = rows.stream()
                .map(this::toPerson).collect(Collectors.toList());

        Person largestDuePerson = persons
                .stream()
                .max(Comparator.comparing(Person::getDue))
                .orElseThrow(NoSuchElementException::new);

        Assert.assertEquals(String.format("%s %s", largestDuePerson.getLastName(), largestDuePerson.getFirstName()), "Doe Jason");

    }

    /**
     * element is a row in table
     *
     * @param element
     * @return
     */
    private Person toPerson(WebElement element) {
        String lastName = element.findElements(By.tagName("td")).get(0).getText();
        String firstname = element.findElements(By.tagName("td")).get(1).getText();
        String email = element.findElements(By.tagName("td")).get(2).getText();
        Float due = Float.valueOf(element.findElements(By.tagName("td")).get(3).getText().trim().replace("$", ""));
        String website = element.findElements(By.tagName("td")).get(4).getText();
        return new Person(firstname, lastName, email, website, due);
    }
}
```
--> [Finding Max/Min in a Collection with Java8 Stream](https://www.baeldung.com/java-collection-min-max)