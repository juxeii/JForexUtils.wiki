This page describes how you can execute merge operations. Dukascopy explained the merge process in more detail [`here`](https://www.dukascopy.com/wiki/#Merge_Positions). **If you have a Global Account with Dukascopy the content of this page does not apply, since merge operations are disabled!**

#### Simple Merge
`OrderUtil` allows you to execute a simple merge operation as follows:
```java
orderutil
	.mergeOrders("MyMergeLabel", toMergeOrders)
	.subscribe();
```
where `toMergeOrders` refers to a `Collection<IOrder>` of orders. This call is semantically equal to the [`native API call`](https://www.dukascopy.com/client/javadoc/com/dukascopy/api/IEngine.html#mergeOrders(java.lang.String,%20java.util.Collection)), with the exception that the size of the collection is checked. If there are less than two orders the operation is ignored.

#### Complex Merge
The process of merging requires from all involved orders that all stop-loss and take-profit prices are removed before the merge call. This applies also for the above simple merge operation where you as the user has to make all these changes to the involved orders.

This is not a simple task and JForexUtils tries to help you here in automating things in a very flexible way.
Two sidenotes on this:
- It is not clear why Dukascopy itself does not provide an API which takes care of merging in one go.
- This feature of `OrderUtil` is by far the most complex of the entire library!

We start to explain the complex merge feature by looking at the method signature:
```java
public Observable<OrderEvent> mergeOrders(final Collection<IOrder> toMergeOrders,
                                          final MergeCommand command)
```