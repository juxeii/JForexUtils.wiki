This page describes the classes for working with [`Instruments`](https://www.dukascopy.com/client/javadoc/com/dukascopy/api/Instrument.html).

## InstrumentFactory
**Class: `InstrumentFactory` / Package: `com.jforex.programming.instrument`**

This class provides factory methods for creating Instruments from various sources. Since its public API is static, you must use it in a static way.

#### Creating an instrument
Here's how you create an Instrument from a string:
```java
Optional<Instrument> maybeInstrument = InstrumentFactory.maybeFromName("EUR/USD");
maybeInstrument.ifPresent(instrument->System.out.println("Created instrument: "+instrument));
```
The method `maybeFromName` returns an `Optional<Instrument>` and in case an invalid string(such as `"EFRUSD"`) is provided, the Optional would be empty. If you provide an inverted Instrument name such as `"USD/EUR"`, the resulting Instrument is again EUR/USD.

Here's how you create an Instrument from two [`ICurrency`](https://www.dukascopy.com/client/javadoc/com/dukascopy/api/ICurrency.html) instances:
```java
Optional<Instrument> maybeInstrument = 
                InstrumentFactory.maybeFromCurrencies(CurrencyFactory.EUR, CurrencyFactory.USD);
maybeInstrument.ifPresent(instrument->System.out.println("Created instrument: "+instrument));
```
The method `maybeFromCurrencies` returns an `Optional<Instrument>` and in case of an invalid currency pair(such as `maybeFromCurrencies(CurrencyFactory.EUR, CurrencyFactory.EUR)`), the Optional would be empty. The order of the provided currency pair does not matter, so you could have written `maybeFromCurrencies(CurrencyFactory.USD, CurrencyFactory.EUR)` with the same resulting Instrument. Here you see another utility class of JForexUtils -`CurrencyFactory`- in action, which provides an easy access to ICurrency instances. See the dedicated wiki page for `CurrencyFactory`.

#### Creating instruments by combining currencies
Suppose you want to trade multiple instruments as a portfolio strategy. You may want all possible currency combinations from `"EUR", "USD", "GBP", "JPY"` construction the set of instruments `"EUR/USD", "EUR/GBP", "EUR/JPY", "USD/JPY", "GBP/USD", "GBP/JPY"`. So, instead of writing
```java
Set<Instrument> instruments = new HashSet<>();
instruments.add(Instrument.EURUSD);
instruments.add(Instrument.EURGBP);
instruments.add(Instrument.EURJPY);
instruments.add(Instrument.USDJPY);
instruments.add(Instrument.GBPUSD);
instruments.add(Instrument.GBPJPY);
```
you can now write
```java
Set<ICurrency> currencies = CurrencyFactory.fromNames("EUR", "USD", "GBP", "JPY");
Set<Instrument> instruments = InstrumentFactory.combineAllFromCurrencySet(currencies);
```
This method `combineAllFromCurrencySet` is a nice and correct shortcut in combining currencies to all possible instruments. Imagine you would add more and more currencies, the number of instruments grows very fast and you don't want to add them by hand, do you?

The second method for combining currencies to instruments is `combineAllWithAnchorCurrency`. Suppose you want to trade all `"EUR"` related instruments with `"USD", "GBP", "JPY"` currencies, which are `"EUR/USD", "EUR/GBP", "EUR/JPY"`.
Here's the simple solution:
```java
Set<ICurrency> partnerCurrencies = CurrencyFactory.fromNames("USD", "GBP", "JPY");
Set<Instrument> instruments =
		InstrumentFactory.combineAllWithAnchorCurrency(CurrencyFactory.EUR, partnerCurrencies);
```

## InstrumentUtil
**Class: `InstrumentUtil` / Package: `com.jforex.programming.instrument`**

The class `InstrumentUtil` acts like a wrapper around `Instrument` and provides very useful method which are tedious to implement via the native API. An instance of `InstrumentUtil `can be obtained from `JForexUtil`.
Most of the methods are easy to understand and the next snippet show some of them:
```java
InstrumentUtil instrumentUtil = jForexUtil.instrumentUtil(Instrument.EURUSD);
// Receiving quotes and spread
double ask = instrumentUtil.askQuote();
double bid = instrumentUtil.bidQuote();
ITick tick = instrumentUtil.tickQuote();
IBar bar = instrumentUtil.barQuote(barParams);

// Calculations
double spread = instrumentUtil.spread();
double convertedAmount = instrumentUtil.convertAmount(0.123,
													  Instrument.GBPAUD,
													  OfferSide.ASK);
double pipValueInCurrency = instrumentUtil.pipValueInCurrency(0.123,
															  CurrencyFactory.GBP,
															  OfferSide.BID);
```
You see how easy it is to receive the latest quotes for an instrument. Compare this with directly using the [`IHistory methods`](https://www.dukascopy.com/client/javadoc/com/dukascopy/api/IHistory.html). 

The calculation examples are also very powerful. Sometimes you want to get the current spread of an instrument and there is no direct support in the native API. As you see, with `InstrumentUtil` it becomes a one liner.

The `convertAmount` method takes an amount, the instrument to convert the amount to, and the offer side. It returns the equivalent amount for the given instrument.

Finally, the `pipValueInCurrency` method takes an amount, a target currency, and the offer side. It returns the current pipValue of the instrument converted to the currency you specified. In this example, since the underlying instrument is `EUR/USD`, the raw pipValue for the amound would be in `USD`. Since we specified `GBP` as the target currency, this pipValue then gets converted with the help of the current rate of `GBP/USD`.

The `InstrumentUtil` class has also some static methods to work with, like getting the instrument name, number of digits etc. For them you don't need to get an instance from `JForexUtil`; here are some examples:
```java
int digits = InstrumentUtil.numberOfDigits(Instrument.EURJPY);
String quoteCurrencyName = InstrumentUtil.quoteCurrencyName(Instrument.EURUSD);
String nameNoSlash = InstrumentUtil.toStringNoSeparator(Instrument.GBPAUD);
```
The `numberOfDigits` method returns three for `JPY` based instruments and five for the all others.
The `quoteCurrencyName` method returns the String of the quote currency, here it is `"USD"`.
The `toStringNoSeparator` method returns the instrument string withoud the slash `"/"`, here it is `"GBPAUD"`.

There are more useful methods for `InstrumentUtil`, please checkout the javadocs to explore them.