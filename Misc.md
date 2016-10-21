This page shows some classes which you might useful.

## StrategyThreadRunner
**Class: `StrategyThreadRunner` / Package: `com.jforex.programming.misc`**

The Dukascopy [`Wiki `](https://www.dukascopy.com/wiki/#Threading) explains that some critical operations need to be run on the strategy thread. In order to avoid all this verbose threading stuff you can use the class `StrategyThreadRunner` which can be obtained from `JForexUtil`. The runner class lets you choose between `actions `and `callables `to run, here are two examples:
```java
StrategyThreadRunner runner = jForexUtil.strategyThreadRunner();

runner.execute(() -> System.out.println("Hello from Action"));
runner.execute(() -> {
	System.out.println("Hello from Callable");
	return 1;
});
```
The `execute` overload for the `action `returns a [`Completable`](http://reactivex.io/RxJava/javadoc/rx/Completable.html), while the `callable `overload returns a [`Single`](http://reactivex.io/documentation/single.html). Check out the javadocs for the exact signatures.