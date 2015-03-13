Welcome to the PluginManager wiki!

# Introduction

The Plug-in architecture is composed of a set of Core APIs and many loadable modules providing additional features or services to an application, referred to as plug-ins.

This level of modularity has a number of benefits:

* Easier parallel feature development
* The ability to mix and match features 
* Enable unit testing at module level
* Speed-up prototyping and foster code re-use

# Concepts

A plug-in is simply a code library that...
 
 is linked/loaded at run-time. 
 exposes one or more C++ interfaces. We call them Extensions 
 requires zero or more C++ interfaces from other plug-ins. we call them Dependencies 

Plug-ins generally provide some kind of service, feature or function. They often depend on other interfaces. Implementation of those interfaces are provided by other plug-ins.