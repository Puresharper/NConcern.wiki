# Presentation
NConcern is a .NET runtime AOP (Aspect-Oriented Programming) lightweight framework written in C# that reduces tangling caused by cross-cutting concerns. Its role is to introduce Aspect-Oriented Programming paradigm with a minimum cost to maximize quality and productivity.

# Features
NConcern AOP Framework is based on code injection at runtime.
* non-intrusive : no need to change the source code or the publishing process.
* friendly : delegates, expressions (linq) or CIL (ILGenerator) can be used to define an aspect
* no configuration : additional configuration files are not required
* no proxy : decoration by inheritance and factory pattern are not required
* low learning curve : get started under 20 minutes
* no installer : single .net library (.dll) to reference
* suited for unit testing : weaving is controlled at runtime
* low performance overhead : injection mechanic is built to be efficient
* limitless : everything except generic methods is supported (coming with next release)
* runtime lifecycle : aspect can be updated/created/removed at runtime

# Roadmap
* Around advice for IDisposable
* Advice inlining in release configuration
* Linq & Reflection advice inlining even in non release configuration
* ...

# Guide
* [[Basics|Basics]]
* [[Aspect|Aspect]]
* [[Advice|Advice]]
* [[Advising|Advising]]
* [[Weaving|Weaving]]
* [[Extensibility|Extensibility]]
* [[Good Practice|Good Practice]]

# More
* NuGet Package : https://www.nuget.org/packages/NConcern/