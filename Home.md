Welcome to the Evobolics data discussion wiki.  The purpose of this wiki is to discuss how to use the data packages provided by Evobolics and discuss general use data(base) guidelines.  

The packages in this project enable cross code support for both Entity Framework and Dapper.  The use of these packages makes it relatively easy to make 

# How to Use

**EF Users:**

1.  Install the nuget package E01D.Std.Data.EF.All
2.  Create your POCO
3.  (TO-DO)

**Dapper Users:**
1.  Install the nuget package E01D.Std.Data.Dap.All
2.  Create your POCO
3.  Register your POCOs with the type system and assign a data handler API.


# Packages
This project produces and uses the following packages:
* E01D.Core.Data.Api
* E01D.Core.Data.Configurational.Models
* E01D.Core.Data.Dap.Api
* E01D.Core.Data.EF
* E01D.Core.Data.Framework.Models
* E01D.Core.Data.Sql.Api
* E01D.Core.Data.Sql.ConnectionStrings.Api
* E01D.Core.Data.Sql.Models
* E01D.Core.Data.Sql.SqlServer.Api

All of these projects use architecture patterns defined in the e01d Architecture project.

## Naming Notes
The names of these projects are scheduled to be changed to enable the easy identification of .NET Core libraries.  Thus instead of the packages being named E01D.Core.X, they will be named instead E01D.Std.X.  Std is short for standard, with the idea that libraries starting out with E01D.Std will be the standard Evobolics libraries.

# Dependencies

The data projects in this project depend upon the core type library and object library packages that are part of the hub project.    