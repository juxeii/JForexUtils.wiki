JForexUtils is a collection of user-friendly, robust and useful tools for working with the <a href="https://www.dukascopy.com/wiki/#">JForex API</a> from <a href="https://www.dukascopy.com">Dukascopy</a>.
It basically wraps the most used native API calls to provide a much cleaner and less cumbersome way of working.

**This wiki is based on version 0.9.7 and above.**

### JForexUtils relies on Java 8

With the advent of Java 8 many powerful new features like Streams, lambdas etc. made it to the language. With correct usage of these tools, source code becomes more succinct and declarative. 

**Warning: JForexUtils is not compatible with Java versions < 8!** 

### JForexUtils focuses on a declarative style

A primary developing goal is to provide the user with a declarative programming style. Many objects can be created by Builders and with the usage of RxJava all data flows can also be written in a declarative way. This keeps the library and user code more read- and maintainable.

### JForexUtil uses <a href="https://github.com/ReactiveX/RxJava">RxJava</a>.

A trading strategy creates, changes and closes orders frequently during its run. Since all of these operations involve a server client communication, JForexUtils makes heavy use of the RxJava library. This way, the user can specify many communication handlers in case of success, failure or reject.

**Make sure you have basic understanding of RxJava before using JForexUtils.**
