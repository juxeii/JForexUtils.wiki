## Usage within strategies
**Class: `JForexUtil` / Package: `com.jforex.programming.init`**

JForexUtils is message and event driven by the JForex framework. In order to forward all events to the library, one has to create an instance of the `JForexUtil `class. 

Here's a minimal example of how you can start using JForexUtils in your `IStrategy `file:

```java
public class JFSkeletonStrategy implements IStrategy {

    private JForexUtil jForexUtil;

    @Override
    public void onStart(final IContext context) throws JFException {
        jForexUtil = new JForexUtil(context);
    }

    @Override
    public void onTick(final Instrument instrument,
                       final ITick tick) throws JFException {
        jForexUtil.onTick(instrument, tick);
    }

    @Override
    public void onBar(final Instrument instrument,
                      final Period period,
                      final IBar askBar,
                      final IBar bidBar) throws JFException {
        jForexUtil.onBar(instrument,
                         period,
                         askBar,
                         bidBar);
    }

    @Override
    public void onMessage(final IMessage message) throws JFException {
        jForexUtil.onMessage(message);
    }

    @Override
    public void onStop() throws JFException {
        jForexUtil.onStop();
    }

    @Override
    public void onAccount(final IAccount account) throws JFException {
    }
}
```
As you can see, only minimal changes are needed to get JForexUtils running.
The `JForexUtil `class is the main container/factory for many other useful classes which are described in detail on the other wiki pages.

## Usage with standalone JForex API
**Class: `ClientUtil `/ Package: `com.jforex.programming.client`**

JForexUtils can also be used a useful utility for working with the <a href="https://www.dukascopy.com/wiki/#JForex_SDK">standalone JForex API</a>.
The class `ClientUtil `provides various helper methods for working with the <a href="https://www.dukascopy.com/client/javadoc/com/dukascopy/api/system/IClient.html">IClient</a> instance.
All you need is the IClient/ITesterClient instance(together with your <a href="https://www.dukascopy.com/client/javadoc/com/dukascopy/api/system/IClient.html#setCacheDirectory(java.io.File)">cachePath</a>) and provide it as the first parameter to the `ClientUtil` class.

Here's a minimal example of how you can start using `ClientUtil` in your Java app:

```java
public static void main(String[] args) throws Exception {
        final IClient client = ClientFactory.getDefaultInstance();
        ClientUtil clientUtil = new ClientUtil(client, "yourCachePath");
}
```
All features of `ClientUtil` are described in detail on other wiki pages.