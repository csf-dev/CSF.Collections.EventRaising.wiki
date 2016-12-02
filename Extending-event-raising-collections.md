There are two abstract types which present the opportunity to extend this library to support additional collection types.  These are:

* **`CSF.Collections.EventRaising.EventRaisingCollectionBase<TItem>`**
* **`CSF.Collections.EventRaising.EventRaisingCollectionWrapperBase<TCollection,TItem>`**

## Implementing a new collection type
Your new collection type should inherit from the generic `EventRaisingCollectionBase<TItem>` type, and also implement the appropriate interface for the collection type.  You must then provide public implementations of all of the methods on that collection type's interface (minus those already provided by `ICollection<T>`).

The base class provides the `protected` property **`SourceCollection`**, which provides access to the source collection instance.  Methods which only read the state of the collection and make no changes can be redirected straight into that source collection instance.

Methods which alter the state of the collection should call the appropriate event triggering methods:

* `HandleBeforeAdd`
* `HandleBeforeAdd`
* `HandleBeforeAdd`