This page describes the classes for working with [`Instruments`](https://www.dukascopy.com/client/javadoc/com/dukascopy/api/Instrument.html).

## InstrumentFactory
**Class: `InstrumentFactory` / Package: `com.jforex.programming.instrument`**

This class provides factory methods for creating Instruments from various sources. Since its public API is static, you must use it in a static way.

#### Creating an instrument
Here's how you create an Instrument from a string:
```java
final Optional<Instrument> maybeInstrument = InstrumentFactory.maybeFromName("EUR/USD");
maybeInstrument.ifPresent(instrument->System.out.println("Created instrument: "+instrument));
```
The method `maybeFromName` returns an `Optional<Instrument>` and in case an invalid string(such as `"EFRUSD"`) is provided, the Optional would be empty. If you provide an inverted Instrument name such as `"USD/EUR"`, the resulting Instrument is again EUR/USD.

Here's how you create an Instrument from two [`ICurrency`](https://www.dukascopy.com/client/javadoc/com/dukascopy/api/ICurrency.html) instances:
```java
final Optional<Instrument> maybeInstrument = 
                InstrumentFactory.maybeFromCurrencies(CurrencyFactory.EUR, CurrencyFactory.USD);
maybeInstrument.ifPresent(instrument->System.out.println("Created instrument: "+instrument));
```
The method `maybeFromCurrencies` returns an `Optional<Instrument>` and in case of an invalid currency pair(such as `maybeFromCurrencies(CurrencyFactory.EUR, CurrencyFactory.EUR)`), the Optional would be empty. The order of the provided currency pair does not matter, so you could have written `maybeFromCurrencies(CurrencyFactory.USD, CurrencyFactory.EUR)` with the same resulting Instrument. Here you see another utility class of JForexUtils -`CurrencyFactory`- in action, which provides an easy access to ICurrency instances. See the dedicated wiki page for `CurrencyFactory`.