# Usage
TaskRunner was written in C# and relies on Windows functionalities. The only prerequisites are:

* A Windows System (7 / 8.x / 10)
* An installed .NET Framework (at least .NET 4.5) 

Furthermore, you need the following knowledge when using TaskRunner:

* Basic knowledge of XML (tags, attributes, escaping etc.)
* Basic knowledge how to run a command line application
* Basic knowledge about the Windows task scheduler or the local group policy editor (gpedit.msc) if you want to use TaskRunner as proxy app

# Development
There are no special prerequisites or dependencies regarding the development.
However, a port to another Operating System may be difficult due to the usage of several (.NET included) Windows libraries, e.g. functionalities to manipulate the Windows Registry.