This page describes how you can execute merge operations. Dukascopy explained the merge process in more detail [`here`](https://www.dukascopy.com/wiki/#Merge_Positions). **If you have a Global Account with Dukascopy the content of this page does not apply, since merge operations are disabled!**

### Simple Merge
`OrderUtil` allows you to execute a simple merge operation as follows:
```java
orderutil
	.mergeOrders("MyMergeLabel", toMergeOrders)
	.subscribe();
```
where `toMergeOrders` refers to a `Collection<IOrder>` of orders. This call is semantically equal to the [`native API call`](https://www.dukascopy.com/client/javadoc/com/dukascopy/api/IEngine.html#mergeOrders(java.lang.String,%20java.util.Collection)), with the exception that the size of the collection is checked. If there are less than two orders the operation is ignored.

### Complex Merge
The process of merging requires from all involved orders that all stop-loss(SL) and take-profit prices(TP) are removed before the merge call. This applies also for the above simple merge operation where you as the user has to make all these changes to the involved orders.

This is not a simple task and JForexUtils tries to help you here in automating things in a very flexible way.
Two sidenotes on this:
- It is not clear why Dukascopy itself does not provide an API which takes care of merging in one go.
- This feature of `OrderUtil` is by far the most complex of the entire library!

We start to explain the complex merge feature by looking at the method signature:
```java
public Observable<OrderEvent> mergeOrders(final Collection<IOrder> toMergeOrders,
                                          final MergeCommand command)
```
The first parameter is the set of orders which have to be merged and the second parameter is builder for specifying how to remove stoploss and takeprofit.

Let's see the most minimal complex merge operation in action:
```java
MergeCommand command = MergeCommand
	.newBuilder("MyMergeLabel")
	.build();

orderutil
	.mergeOrders(toMergeOrders, command)
	.subscribe();
```
The `MergeCommand` builder requires only the merge label as mandatory parameter. Running this example, the following happens behind the scenes:

1. Remove all stop loss prices in parallel from the orders in the `toMergeOrders` set. Parallel means that these tasks do not follow sequentially(in case of success), but are all sent to the server at once.
2. Remove all take profit prices in parallel from the orders in the `toMergeOrders` set. Parallel means that these tasks do not follow sequentially(in case of success), but are all sent to the server at once.
3. Now merge the orders from `toMergeOrders`.

Steps 1.) and 2.) are also done in a parallel fashion, so there is no guarantee that the stop loss prices are all removed before the take profit prices and vice versa. Again, this is the minimal example and the algorithm for removing SL and TP takes default values since no other were specified. You will later see how you can tailor this algorithm to your needs.

_If you have ever done a merge operation with the Dukascopy API, you will see the huge difference in complexity and readability. With only a few lines of code you can do a complex merge operation without loops, waiting for orders or other disturbing stuff. Try it out and you will never want to use the native merge again :)_

#### Tailor removal of SL/TP with `MergeCommand`
