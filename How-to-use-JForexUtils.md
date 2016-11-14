## General
To start with JForexUtils in your strategy, you just extend from `JForexUtilsStrategy`. This class is a wrapper for the normal `IStrategy` interface which is required by the framework.

Here's a minimal example of a strategy which is ready for use:

```java
public class Strategy extends JForexUtilsStrategy {

    @Override
    protected void onJFStart(final IContext context) throws JFException {
    }

    @Override
    protected void onJFTick(final Instrument instrument,
                            final ITick tick) throws JFException {
    }

    @Override
    protected void onJFBar(final Instrument instrument,
                           final Period period,
                           final IBar askBar,
                           final IBar bidBar) throws JFException {
    }

    @Override
    protected void onJFMessage(final IMessage message) throws JFException {
    }

    @Override
    protected void onJFStop() throws JFException {
    }

    @Override
    protected void onJFAccount(final IAccount account) throws JFException {
    }
}
```
As you can see, this strategy looks very similar to the standard instances of `IStrategy`. The only differences are the method names which have a _JF_ as an infix extension. The other semantics stay exactly the same as with `IStrategy`.

## Usage within JForexClient
If you want to use strategies within the JForexClient you have to include the JForexUtils library with all its dependencies(the uberJar version.)
Here's an example of how this looks like:
```java
package jforex;

import java.util.*;

import com.dukascopy.api.*;
import java.io.*;
import com.jforex.programming.strategy.JForexUtilsStrategy;

@RequiresFullAccess
@Library("D:/path/to/your/copy/of/JForexUtilsUberJar-0.9.8.jar")
public class Strategy extends JForexUtilsStrategy {

    @Override
    protected void onJFStart(final IContext context) throws JFException {
    }

    @Override
    protected void onJFTick(final Instrument instrument,
                            final ITick tick) throws JFException {
    }

    @Override
    protected void onJFBar(final Instrument instrument,
                           final Period period,
                           final IBar askBar,
                           final IBar bidBar) throws JFException {
    }

    @Override
    protected void onJFMessage(final IMessage message) throws JFException {
    }

    @Override
    protected void onJFStop() throws JFException {
    }

    @Override
    protected void onJFAccount(final IAccount account) throws JFException {
    }
}
```
Just change the path name to your local path and you are ready.
**Working directly with the JForexClient has many limitations. As of now, you can not use lambdas and many other Java 8 related features. This makes the usage of JForexUtils not as pleasant as it is if you would work with a standalone application/library. For the remainder of this wiki, all examples are Java 8 compliant and we will ignore the JForexClient.**


## Usage with standalone JForex API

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