The following is a short summary of each of the packages which this repository provides. 

## Core API for ORMs
The package **CSF.ORM** provides a very basic abstraction for the use of an ORM. It provides an API which is intended to cover the most common usages, plus an in-memory implementation for purposes such as unit/integration testing or prototyping, where a "real" database is not desired or available.

## ORM entity types
The package **CSF.Entities** provides some types which help describe *entities* within the context of an ORM.

## ORM/entity integration
The package **CSF.ORM.Entities** brings together the basic ORM API and the entity types. The API presented in this package offers convenience and simplicity when working with entities.

## NHibernate providers for the ORM API
Two packages (depending upon desired version); **CSF.ORM.NHibernate4** and **CSF.ORM.NHibernate5** provide an implementation of the ORM API for NHibernate versions 4.x and 5.x respectively.

## ORM persistence tester
A few related packages provide a way to automate tests upon an ORM/NHibernate configuration. The tests performed include saving an ORM entity to a database, then getting that save entity from the database and verifying that what was retrieved matches what was saved. The packages are:

* **CSF.PersistenceTester.Core** - the common testing logic
* **CSF.PersistenceTester.NHibernate** - implementation of Core logic for NHibernate
* **CSF.PersistenceTester.NUnit** - integration with NUnit 3.x