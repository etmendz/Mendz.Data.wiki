# Welcome to the Mendz.Data wiki!
Mendz.Data provides tools and guidance for creating data access contexts and repositories. It contains classes and types that can be used to create data context and repository class libraries that "hide" or "shield" data access details, specifics and technicalities from the application layer.
## Announcements
Date | Description
---- | -----------
1/27/2020 | Released v1.3.0. Note breaking changes: I\*Async interfaces renamed to IAsync\* name format. Also, the Context property now have a properly declared "protected set" feature.
11/7/2017 | Released v1.1.1.
10/12/2017 | Released v1.1.0<br />*Mendz.Data.EntityFramework 1.0.0 is now obsolete. Mendz.Data.EntityFramework 1.0.0 is compatible only with Mendz.Data 1.0.0. The recommendation is to use Mendz.Data 1.1.0 or higher to define EF repositories derived from Mendz.Data.Common.DbRepositoryBase. See samples listed below.*
10/7/2017 | Released v1.0.0
## Namespaces
### Mendz.Data
Provides classes and types for representing general data settings and information.
#### Contents
Name | Description
---- | -----------
DataSettings | Represents a DataSettings configuration.
DataSettingOptions | Provides the data setting options.
PagingInfo | Represents paging information.
ResultInfo | Represents a result information.
### Mendz.Data.Common
Provides classes and types for defining data contexts and repositories.
#### Contents
Name | Description
---- | -----------
IDbDataContext | Defines a database context.
IDbDataTransaction | Defines a database/context transaction.
GenericDbDataContextBase | The base implementation of a generic database context.
DbDataContextBase | The base implementation of a database context.
EndTransactionMode | Enumerates the modes to end a transaction: to commit or to rollback.
DbRepositoryBase | The base repository.
ResultInfoExtensions | Provides extenstions to ResultInfo.
EntityFrameworkDataSettingOption | Provides the data setting options for DbContext instance access.
### Mendz.Data.Repository
Provides CRUDS interfaces for building repositories. Also provides DbRepositoryException.
#### Contents
Name | Description
---- | -----------
IDbDataCreatable | Defines a database data that can be created.
IDbDataReadable | Defines a database data that can be read.
IDbDataUpdatable | Defines a database data that can be updated.
IDbDataDeletable | Defines a database data that can be deleted.
IDbDataSearchable | Defines a database data that can be searched.
DbRepositoryException | Represents a repository exception.
### Mendz.Data.Repository.Async
Provides asynchronous CRUDS interfaces for building repositories.
#### Contents
Name | Description
---- | -----------
IAsyncDbDataCreatable | Defines a database data that can be created asynchronously.
IAsyncDbDataReadable | Defines a database data that can be read asynchronously.
IAsyncDbDataUpdatable | Defines a database data that can be updated asynchronously.
IAsyncDbDataDeletable | Defines a database data that can be deleted asynchronously.
IAsyncDbDataSearchable | Defines a database data that can be searched asynchronously.
## Examples
* [TestDbContext](https://github.com/etmendz/Mendz.Data/wiki/Sample:-TestDbContext) shows how to create a semi-self-initializing DbContext instance.
* [EFTestRepositories](https://github.com/etmendz/Mendz.Data/wiki/Sample:-EFTestRepositories) shows a sample repository that derives from DbRepositoryBase and implements the Mendz.Data.Repository CRUDS interfaces.
* [TestController](https://github.com/etmendz/Mendz.Data/wiki/Sample:-EFTestMVC-Controllers-TestController) shows how to use EFTestRepositories in a controller.
* [EFTestMVC](https://github.com/etmendz/Mendz.Data/wiki/Sample:-EFTestMVC) walks through creating an ASP.Net Core MVC application using Mendz.Data.
## Download
[NuGet package](https://www.nuget.org/packages/Mendz.Data/)
