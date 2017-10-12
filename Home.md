# Welcome to the Mendz.Data wiki!
Mendz.Data provides tools and guidance for creating data access contexts and repositories. It contains classes and types that can be used to create data context and repository class libraries that "hide" or "shield" data access details, specifics and technicalities from the application layer.
## Contents
Namespace | Description
---- | -----------
Mendz.Data | Provides classes and types for representing general data settings and information.
Mendz.Data.Common | Provides classes and types for defining data contexts and repositories.
Mendz.Data.Repository | Provides CRUDS interfaces for building repositories. Also provides DbRepositoryException.
Mendz.Data.Repository.Async | Provides asynchronous CRUDS interfaces for building repositories.
## Announcements
Date | Description
---- | -----------
10/12/2017 | Released v1.1.0<br />*Mendz.Data.EntityFramework 1.0.0 is now obsolete. Mendz.Data.EntityFramework 1.0.0 is compatible only with Mendz.Data 1.0.0. The recommendation is to use Mendz.Data 1.1.0 to define EF repositories derived from Mendz.Data.Common.DbRepositoryBase. See samples listed below.*
10/7/2017 | Released v1.0.0
## Examples
* [TestDbContext](https://github.com/etmendz/Mendz.Data/wiki/Sample:-TestDbContext) shows how to create a semi-self-initializing DbContext instance.
* [EFTestRepositories](https://github.com/etmendz/Mendz.Data/wiki/Sample:-EFTestRepositories) shows a sample repository that derives from DbRepositoryBase and implements the Mendz.Data.Repository CRUDS interfaces.
* [TestController](https://github.com/etmendz/Mendz.Data/wiki/Sample:-EFTestMVC-Controllers-TestController) shows how to use EFTestRepositories in a controller.
* [EFTestMVC](https://github.com/etmendz/Mendz.Data/wiki/Sample:-EFTestMVC) walks through creating an ASP.Net Core MVC application using Mendz.Data.
## Download
[NuGet package](https://www.nuget.org/packages/Mendz.Data/)
