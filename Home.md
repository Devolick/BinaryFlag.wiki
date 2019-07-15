# Welcome to the BinaryFlag wiki!

**.NET 3.5 minimum only for MSSQL** [Nuget](https://www.nuget.org/packages/BinaryFlag.NET/1.0.5)

**Standard 1.0.0 minimum only for C# Code** [Nuget](https://www.nuget.org/packages/BinaryFlag.Standard/1.0.0)

Here I had create small code for big binary data to set and check for flag. Is work like bitwise with Int32 type. Flag length can be work with int max value for BitArray. You can get information for detail with how to create your own library for SQL Management Studio by following this [link](https://docs.microsoft.com/en-us/sql/relational-databases/clr-integration-database-objects-user-defined-functions/clr-user-defined-functions?view=sql-server-2017).

In order to install the library in your SQL Management Studio, you need to build the library into the Release assembly. It is important to understand that for importing it is necessary that the library be on the right machine, and not over the network or LAN, in order to indicate the full physical path.

**Important**
to enable clr in SQL Management Studio [link](https://docs.microsoft.com/en-us/sql/relational-databases/clr-integration/clr-integration-enabling?view=sql-server-2017).

**Import SQL**

CREATE ASSEMBLY BinaryFlag FROM 'C:\Your_Path\BinaryFlag.dll';
GO

CREATE FUNCTION dbo.HasBinaryFlag(@index INT, @binary VARBINARY(MAX)) RETURNS BIT
AS EXTERNAL name BinaryFlag.[BinaryFlag.NET.Functions.BinaryFunctions].SQLHasBinaryFlag;
GO

CREATE FUNCTION dbo.SetBinaryFlag(@index INT, @flag BIT, @binary VARBINARY(MAX)) RETURNS VARBINARY(MAX)
AS EXTERNAL name BinaryFlag.[BinaryFlag.NET.Functions.BinaryFunctions].SQLSetBinaryFlag;
GO

CREATE FUNCTION dbo.FindBinaryIndexes(@binary VARBINARY(MAX), @separator NVARCHAR(MAX)) RETURNS NVARCHAR(MAX)
AS EXTERNAL name BinaryFlag.[BinaryFlag.NET.Functions.BinaryFunctions].SQLFindBinaryIndexes;
GO

CREATE FUNCTION dbo.CreateBinaryIndexes(@separatedIndexes NVARCHAR(MAX), @separator NVARCHAR(MAX)) RETURNS VARBINARY(MAX)
AS EXTERNAL name BinaryFlag.[BinaryFlag.NET.Functions.BinaryFunctions].SQLCreateBinaryIndexes;
GO

To update the library, you must use ` ALTER assembly `. If you decide to delete the library, you will need to remove all functions first, after which it will be available for deletion.

## C# Methods

SetBinaryFlag - _Sets the flag to the specified index. Using this method, you can create biner data with a flag. Equally important is the parameter cleanTail which by default is true, and this help to cuts unnecessary zeros data from the binary data._

HasBinaryFlag - _This method allows you to check whether the flag is set (true)._

FindBinaryIndexes - _This method allows you to find all the indices in binary data._

CreateBinaryIndexes - _This method allows you to create binary data from a collection of indexes._