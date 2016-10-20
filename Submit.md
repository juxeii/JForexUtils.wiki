This page describes how you can create and submit orders.

## OrderParams
**Class: `OrderParams` / Package: `com.jforex.programming.order`**

Before submitting a new order one has to specify some mandatory and some optional parameters of the order.
By looking at the [`IEngine page from Dukascopy`](https://www.dukascopy.com/client/javadoc/com/dukascopy/api/IEngine.html) you see that there exists many overloads of the `submitOrder` method. It is very hard to remember which method to use and the order of the parameters is also cumbersome to work with.

Here comes the class `OrderParams` to the rescue which provides a fluent builder for defining all your order parameters. This class has a static API so you can use directly without an instance.
Here's a minimal example of how you can define an `OrderParams` instance:
```java
OrderParams eurusdParams = OrderParams
	.forInstrument(Instrument.EURUSD)
	.withOrderCommand(OrderCommand.BUY)
	.withAmount(0.001)
	.withLabel("TestLabel")
	.build();
```
This reads a lot simpler then the native API `submitOrder` methods and is also more flexible. This example only specifies the mandatory parameters. The next snippet defines also all optional parameters:
```java
OrderParams eurusdParams = OrderParams
	.forInstrument(Instrument.EURUSD)
	.withOrderCommand(OrderCommand.BUYLIMIT)
	.withAmount(0.001)
	.withLabel("TestLabel")
	.stopLossPrice(1.1234)
	.takeProfitPrice(1.1290)
	.goodTillTime(0L)
	.price(0.0)
	.slippage(2.0)
	.comment("Full parameter specified")
	.build();

OrderParams audusdParams = eurusdParams
	.clone()
	.forInstrument(Instrument.AUDUSD)
	.build();
```
After specifying an optional parameter you can always finish the creation of the instance by calling `build()`. Another nice feature of `OrderParams` is the possibility to clone an existing object and overwrite only that part you want to change(e.g. the instrument as in the above example). This saves a lot of typing and enables good reuse.

## Submit Order
After creating an `OrderParams` object we can finally submit a new order to the server. All we need to do is calling `submitOrder` on the `OrderUtil` instance(see the [`Order handling page`](https://github.com/juxeii/JForexUtils/wiki/Order-Handling) on how to obtain the `OrderUtil` instance).

Here's an example of submitting an order:
```java
 OrderParams eurusdParams = OrderParams
	.forInstrument(Instrument.EURUSD)
	.withOrderCommand(OrderCommand.BUYLIMIT)
	.withAmount(0.001)
	.withLabel("TestLabel")
	.build();

orderutil
	.submitOrder(eurusdParams)
	.subscribe(orderEvent -> {
		final IOrder order = orderEvent.order();
		final OrderEventType type = orderEvent.type();
		System.out.println("Received order event for order " + order.toString()
				+ " with type " + type);
	},
			   err -> System.out.println("Error occured! " + err.getMessage()));
```
The signature of `submitOrder` is 
```java 
public Observable<OrderEvent> submitOrder(final OrderParams orderParams)
 ```
which needs some explanation.

First, the only parameter is an `OrderParams` instance as described above. The return type is a RxJava `Observable<OrderEvent>` which means that you subscribe to a stream of `OrderEvent` instances.

The class `OrderEvent` provides access to the created order and the current `OrderEventType` for the submit process. For example, one order event type is `OrderEventType.SUBMIT_OK` which indicates that the order was submitted successfully(but not yet filled). Check the javadoc for details about `OrderEvent` and `OrderEventType`.
As is defined by Rxjava calling `submitOrder` without `subscribe` will not start the submission.