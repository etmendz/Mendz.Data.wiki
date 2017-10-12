1. In Visual Studio, create a .Net Core class library project called TestDbContext.
2. Add a reference to [Mendz.Data](https://www.nuget.org/packages/Mendz.Data).
3. Add a reference to [Microsoft.EntityFrameworkCore](https://www.nuget.org/packages/Microsoft.EntityFrameworkCore/).
4. Add a reference to [Microsoft.EntityFrameworkCore.SqlServer](https://www.nuget.org/packages/Microsoft.EntityFrameworkCore.SqlServer/).
5. Add a reference to [TestModels](https://github.com/etmendz/Mendz/wiki/Sample:-TestModels).
6. Add a class file named TestContext.cs, and enter the following:
```C#
using Mendz.Data;
using Mendz.Data.Common;
using Microsoft.EntityFrameworkCore;
using TestModels;

namespace TestDbContext
{
    public class TestContext : DbContext
    {
        public DbSet<Test> Test { get; set; }

        protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
        {
            optionsBuilder.UseSqlServer(DataSettingOptions.ConnectionStrings[EntityFrameworkDataSettingOption.Name]);
        }
    }
}
```
