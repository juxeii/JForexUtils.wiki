## Usage within strategies

JForexUtils is message and event driven by the JForex framework. In order to forward all events to the library, one has to create an instance of the JForexUtil class. The import package for this class is _com.jforex.programming.init.JForexUtil_.

Here's a minimal example of how you can start using JForexUtils in your IStrategy file:

```java
import com.jforex.programming.init.JForexUtil;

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

## Usage with standalone JForex API

JForexUtils can also be used a useful utility for working with the standalone JForex API.
The class _com.jforex.programming.client.ClientUtil_ provides various helper methods for working with the <a href="https://www.dukascopy.com/client/javadoc/com/dukascopy/api/system/IClient.html">IClient</a> instance.
All you need is the IClient/ITesterClient instance(together with your <a href="https://www.dukascopy.com/client/javadoc/com/dukascopy/api/system/IClient.html#setCacheDirectory(java.io.File)">cachePath</a>) and provide it as the first parameter to the ClientUtil class:

```java
import com.jforex.programming.client.ClientUtil;

public void initClientUtil() {
    IClient client = ClientFactory.getDefaultInstance();
    ClientUtil clientUtil = new ClientUtil(client, "yourCachePath");
}
```