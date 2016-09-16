* Cílem -> změnit myšlení :)

> Věc je dokonalá až když z ní není co odebrat.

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
list.stream().filter(s -> s.length() == 0).forEach((s) -> System.out.println(s) );
```