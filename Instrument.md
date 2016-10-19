This page describes the classes for working with [`Instruments`](https://www.dukascopy.com/client/javadoc/com/dukascopy/api/Instrument.html).

**Class: `InstrumentFactory` / Package: `com.jforex.programming.instrument`**
This class provides factory methods for creating Instruments from various sources. Since its public methods are all static, you must use it in a static way.

First we create an Instrument from a string:
```java
final Optional<Instrument> maybeInstrument = InstrumentFactory.maybeFromName("EUR/USD");
maybeInstrument.ifPresent(instrument->System.out.println("Created instrument: "+instrument));
```
The method `maybeFromName` returns an `Optional<Instrument>` and in case an invalid string(such as `EFRUSD`) is provided, the Optional would be empty.