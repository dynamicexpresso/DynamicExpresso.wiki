> Can I use Dynamic Expresso in a commercial application?

Yes. Dynamic Expresso is licensed using a [MIT license](http://opensource.org/licenses/MIT) that permit to use it in any kind of application. You just need to preserve the original copyright notice.

> It is possible to write an expresion that work with list/array/enumerable object?

You can only invoke method and property on these objects. Unfortunately for now Dynamic Expresso doesn't support list/enumerables object in expression. You don't have a LINQ support and you cannot iterate. 
I have already planned to add this feature but I don't have an exact release plan. What you can do for now is to create a custom helper class that internally works with these kind of objects. For an example see: https://github.com/davideicardi/DynamicExpresso/blob/develop/test/DynamicExpresso.UnitTest/CollectionHelperTests.cs

> It is possible to iterate over a list/array/enumerable?

No. Currently there isn't support for iteration statements (foreach, for, do, while, ...).
