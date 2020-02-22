Use this libraries in this repository to provide your business logic with a data access layer which combines both the **ease of use** of an ORM, such as NHibernate, and also which is easy to **substitute** for an in-memory implementation, for tasks such as testing or prototyping.

## Solution structure
To use this library, you generally want to be using a solution structure similar to the one shown below.

![](ORM-solution-structure.png)

Green items represent your own Visual Studio projects/assemblies. Light blue items represent the NuGet packages provided by this repository. Arrows show project or package dependencies. Your own solution may in fact be more complex than this, but this is the minimal example to use these packages in an application of any size.

### Domain project does not use NHibernate
Notice how the domain (aka "Business logic") project does not have any dependency upon NHibernate. It depends only upon the ORM API libraries.

### Data layer project provides NHibernate
The implementation for the ORM API is provided by a separate data-layer project. The data layer project is where you would place your NHibernate mappings & logic which gets an `ISessionFactory`.

### Dependency injection brings everything together
A dependency injection project brings the other two projects (domain and data-layer) together. It ensures that the interfaces from the ORM API are provided by NHibernate implementations for production.

## Substituting NHibernate
Particularly when **unit testing** your code, but perhaps if also prototyping divinely, you do not want to use NHibernate or a database of any kind. This is why it is a poor decision to depend upon NHibernate `ISession` *directly* within a domain/business logic project. An NHibernate session is quite difficult to substitute using a library such as [Moq]; particularly so because its Linq extension methods are static and *cannot be mocked* at all.

The **CSF.ORM** package comes with a very simple/naïve in-memory implementation which can be used as a substitute for NHibernate in these circumstances. The in-memory implementation is *definitely not suggested for production use* but it should suffice as a substitute in order to test query logic without a database.
 
[Moq]: https://github.com/moq/moq4