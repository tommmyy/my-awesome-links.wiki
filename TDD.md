* Cílem -> změnit myšlení :)

> Věc není dokonalá, když není, co přidat, ale je dokonalá až když z ní není co odebrat.

## Typy testů
* Manuální
* Unit
* Integrační
* Systémové
* Akceptační

## Proč psát testy
* Hledání chyb
* Ověření scénářů
* Funguje / nefunguje
* Zvýšení kvality
* Předcházení stejným chybám
* Automatizace práce

## Výmluvy
* Nikdy o auto testech neslyšeli a a ni je neviděli.
* Automatizované testy považují za zbytečnost, jejich k=od je bez chyb.
* Chápou výhody automatizovaných testů, ale neví jak nato.
* Pracují v tak rychle měnících se podmínkách, že náklady na tvorbu testu, převyšují jeho platnost.

## 7 principů testování
* Ukazuje přítomnost chyb - Může ukázat na přítomnost chyb
* Vyčerpávájící testování je nemožné - Test. všech kombinací je nemožné (až na triviální případy)
* Včasné testování  test. aktivity nesejí v rámcí živ. cyklu SW začít co nejdříve
* Shlukování chyb - Jedna chyba na sebe "napaluje" další
* Pesticidní paradox - Opakované testy nenaleznou nic - opakovat, opakovat
* Testování je závislé na kontextu  Test je vykonáváno odlišně v různých kontextech (banka X e-shop)
* Falešná představa o neexistenci omylů - nalezení a opravení chyb nepomůže, když je systém nepozitelný

## Úrovně test.
### Testování komponent
* Základ testování: Požadavky na komponenty, detailní návrh, kód
* Objekty test.: Komponenty, programy, konverze dat, DB moduly
* Typicky se realizuje přístupem k testovanému kódu s pomocí unit test. frameworku
* Chyby opravovaný hned ber formální řízení

### Integrační testování

### Systémové testování
* Testuje zasazení do prostředí - systém.
* funkcionální specifikace, reporty a analýzy rizik
* Objekty: Systémové, uživ. a operační manuály, konfig. systému a konfig. Data
* Chování celého systému / produktu
* Funkcionální i nefun. pož.

### Akceptační test.
* Byznys pravidla
* Požadavky, reporty a analýzy rizik
* Procesy, provozní a údržbové procesy uživ. postupy
* Často realizované zákazníkem

## `sys.out.println, debugger`
* Drahé
* Pomalé
* Neefektivní
* Náchylné k chybě lidského faktoru - člověk je tvor líný, monotóní práce je ubíjející (ne pro stroj)

### Dopady
* Delší Release cyklus
* Chyby se odhalí na konci vývojového cyklu
* Problém - máme chyby v RC!

## Automatické testy
* Rychlejší release cyklus
* Test coverage
* Známe slabá místa
* Umožňují lépe pochopit fungování kódu
* Ukazují špatný/dobrý design

```java
// Lukáš Duspiva - ukázka
List<String> list = new ArrayList<>();
list.stream().filter(s -> s.length() != 0).forEach((s) -> System.out.println(s) );
```

# Unit test
* Rychlá zpětná vazba.

* Izolované - Není potřeba stavět celý dům, když je potřeba testovat zvonek; unit testy by měly být 100% izolované od okolí a navzájem. Nemělo by je nijak ovlivnit pořadí v jakém jsou spuštěny nebo že zrovna nejde internet. 

* Detailní a rychlá zpětná vazba - testy by měly prog. rychle poskytnout co nejdet. zpět. v o fung. k´du
* Opakovatelné - Test mosí být spustitelý pro každého, nezávisle na tom jak má nastevené prostředí
* Rychlé
* Refactoring
* Jednoduchost - kód testů by měl být co nejjjed. a co nejsnažší na pochopení. Určitě znáte sásadu DRY (do not repeat yourself). U testů ji narazmeme DAMP (Descriptive And Meaningful Phrases)

# Metoda černé skříňky (black box testing)
* Nemusíte znát implementaci.
* Testuje pouze vstupy a výstupy

# Metoda bílé skříňky (white box testing)
* Skříňka se kontroluje i zevnitř, testy napasujeme na implementaci..

# Testy, kdy?
* Před? nebo po?

## Po?
* když jsou časté změnové požadavky
> Při prototypech by testy psát neměly.

# Frameworky
Dnes se bude řešit pouze Java :(

![Jaaava](http://memecrunch.com/meme/HW7R/java-alien-guy/image.jpg)

* Spock, 
* Groovy, 
* Arquillian, 
* JUnit

## Spock
+ groovy

```groovy
class MathSpec extends Specification {
    def "maximum of two numbers"() {
        expect:
        // exercise math method for a few different inputs
        Math.max(1, 3) == 3
        Math.max(7, 4) == 7
        Math.max(0, 0) == 0
    }
}
```

## [Arquillian](http://arquillian.org/)
* Rozšíření JUnitu
* Primárně integrační testování

## jUnit
* udával trend testování
* nepsaný standard

```
@BeforeClass
@Before
@Test
@After
@AfterClass
```

* [SpringJUnit4ClassRunner](http://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/test/context/junit4/SpringJUnit4ClassRunner.html)
* Při sdílení Spring kontextu **vždy** používat `@BeforeClass` a `@AfterClass` a uklízet po sobě

```java
assertThat(x, is(3));
assertThat(x, is(not(4)));
assertThat(responseString, either(containsString("color")).or(containsString("colour")));
assertThat(myList, hasItem("3"));

@Test(expected = Exception.class)

@Test(timeout=1000)

@Ignore
```

### [TestSuite](http://junit.sourceforge.net/junit3.8.1/javadoc/junit/framework/TestSuite.html)
* shlukování testů

```java
import org.junit.runner.RunWith;
import org.junit.runners.Suite;

@RunWith(Suite.class)
@Suite.SuiteClasses({
  TestFeatureLogin.class,
  TestFeatureLogout.class,
  TestFeatureNavigate.class,
  TestFeatureUpdate.class
})

public class FeatureTestSuite {
  // the class remains empty,
  // used only as a holder for the above annotations
}
```

### Parametrizované testy

```java
@RunWith(Parameterized.class)
public class FibonacciTest {
    @Parameters
    public static Collection<Object[]> data() {
        return Arrays.asList(new Object[][] {     
                 { 0, 0 }, { 1, 1 }, { 2, 1 }, { 3, 2 }, { 4, 3 }, { 5, 5 }, { 6, 8 }  
           });
    }

    private int fInput;

    private int fExpected;

    public FibonacciTest(int input, int expected) {
        fInput= input;
        fExpected= expected;
    }

    @Test
    public void test() {
        assertEquals(fExpected, Fibonacci.compute(fInput));
    }
}
public class Fibonacci {
    public static int compute(int n) {
        int result = 0;

        if (n <= 1) { 
            result = n; 
        } else { 
            result = compute(n - 1) + compute(n - 2); 
        }

        return result;
    }
}
```

# Příklad FizzBuzz 
* metoda _baby steps_
* důraz na čitelnost a dobře pojmenované metody
* při opakování kódu -> refaktor
* **if** lze téměř vždy odstranit: dědičnost, `?:`, hash mapy, map/filter/reduce 

# Mockování v testech

## Stub
* změna interface znamená změnu stubu

## Mock
* Mock je automaticky generovaná třída

## Stub vs. Mock
* Stub - fake implementace 
     * znovupoužitelné
* Mock - uplný fake, většinou skrze pomoc frameworku [Mockito](http://mockito.org/)
    * Smart defaults
    * pro větší test

## [Mockito](http://mockito.org/)
* Velmi pohodlné mockování
* Jednoduchost na použití
* [BDDMockito - BDD version](http://site.mockito.org/mockito/docs/current/org/mockito/BDDMockito.html)

```java
import static org.mockito.Mockito.*;

// mock creation
List mockedList = mock(List.class);

// using mock object - it does not throw any "unexpected interaction" exception
mockedList.add("one");
mockedList.clear();

// selective, explicit, highly readable verification
verify(mockedList).add("one");
verify(mockedList).clear();

///////////////

// you can mock concrete classes, not only interfaces
LinkedList mockedList = mock(LinkedList.class);

// stubbing appears before the actual execution
when(mockedList.get(0)).thenReturn("first");

// the following prints "first"
System.out.println(mockedList.get(0));

// the following prints "null" because get(999) was not stubbed
System.out.println(mockedList.get(999));
```

### Spy
* [Using Spy and Mockito](http://www.baeldung.com/mockito-spy)

# BDD
* Psaní testů jako scénáře
* Scénáře mohou psát zákazníci
* Hodně používáno v JavaScriptu
* Pro Javu: [jBehave](http://jbehave.org/)

# Zavádíme testy do projektu
* Když příjde bug - napíšu failující test, následkně opravím
* Nová věc - nový test
* Test lze zavádět inkrementálně
    * Nový kód
    * Starý kód pokud se do něj šahá
    
# TDD
Metodika způsobu vývoje SW.

> TDD is not about testing!

1. Red
2. Green
3. Refactor (**i testy**)
4. Go to 1.

## Piškvorky

Přístupy:
**Bottom-up**
int[][] board;
UI-Controllers-Domain Model-Data Access - DB Scheme

**Outside-in**
Od business hodnoty. Řešíme problém, nikoliv technické detaily
  
Outside-in is way to go!  
  
## [The Transformation Priority Premise](https://8thlight.com/blog/uncle-bob/2013/05/27/TheTransformationPriorityPremise.html)
* Metodika pro refaktor

## [Three Laws of TDD](http://butunclebob.com/ArticleS.UncleBob.TheThreeRulesOfTdd)
1. You are not allowed to write any production code unless it is to make a failing unit test pass.
2. You are not allowed to write any more of a unit test than is sufficient to fail; and compilation failures are failures.
3. You are not allowed to write any more production code than is sufficient to pass the one failing unit test.

Autorem je "Uncle Bob" - má Youtube channel

## Practices
* **Ideální je jeden assert na test**
* Write the simplest code to pass the test
* write assertions first, act later
* Minimize assertions in each test
* Do not introduce dependencies etween tests
* Use mocks
* Do not use base classes
* Use setup and tear-down methods

## Naming Conventions

> Když nevím, tak tam napíšu "Jahoda", později mě něco smysluplného napadne.

## [Four Rules of Simple design](https://dzone.com/articles/4-rules-simple-design)

1. Passes all the tests.
2. Express every idea we need to express.
3. Contains no duplication. (Nemyslí se ve smyslu kódu, ale logiky aplikace! Při změně by se mělo sahat na malý počet míst.)
4. Minimized the number of classes, methods and other moving parts.

## Packman

__[Kata](http://codingdojo.org/cgi-bin/index.pl?KataPacMan)__

* pacman is on a grid filled with dots
 * pacman has a direction
 * pacman moves on each tick
 * user can rotate pacman
 * pacman eats dots
 * pacman wraps around 
 * pacman stops on wall
 * pacman will not rotate into a wall
 * game score (levels completed, number of dots eaten in this level)
 * monsters...
 * levels
 * animate pacman eating (mouth opens and closes)


# Reference
* [Clean Code](https://www.google.cz/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwiG4e3Vz5PPAhVoJ5oKHbM-B6IQFggbMAA&url=https%3A%2F%2Fwww.amazon.com%2FClean-Code-Handbook-Software-Craftsmanship%2Fdp%2F0132350882&usg=AFQjCNHJDnmWbqzqrhM5Lav_Z6k-PxQEKA&sig2=U_Wm_jEptmXkOgAvftXdnw)
* [TDD by Example](https://www.amazon.com/Test-Driven-Development-Kent-Beck/dp/0321146530) - must have
* [jUnit4 Wiki](https://github.com/junit-team/junit4/wiki)
* [PowerMock](https://github.com/jayway/powermock)
* [Does TDD make sense in a Functional language?](https://www.quora.com/Does-TDD-make-sense-in-a-functional-language)