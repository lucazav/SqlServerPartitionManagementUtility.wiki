### What's New in Release 3.1
* **SQL Server 2014 support**: Added one project in the solution that compiles using the SQL Server 2014 SDK dlls


### What Has Been Fixed
* **Deadlock Issue**: Fixed the deadlock issue when occurring when one instance of the exe was trying to read from _sys.tables_ and the other one was trying to alter the schema with an ALTER TABLE command (you can find the original discussion of this bug [here](https://sqlpartitionmgmt.codeplex.com/discussions/484071)).

* **Catch Block exception**: Fixed the missing throw issue in the catch block of the Run method (you can find the original issue [here](https://sqlpartitionmgmt.codeplex.com/workitem/9870)).
