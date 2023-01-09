The **DbUpdater.EFCore.CLI** enables you to migrate seed or reference data through the command line as well. The EFCore migration builder has a `HasData()` method. However, the method does not allow for easy customization. Developers often want to perform some extra processing and logic before seeding the database. The migration builder does not allow for such customization unless you create extra scripts and deploy them directly to the database. 
The **DbUpdater.EFCore.CLI** exposes an abstract class that qualifies an object as a seeder class. The `AbstractContextSeeder` class has an abstract Seed method with an IServiceScope argument that can be used to get an instance of the data context if it's in the dependency injection tree. The `AbstractContextSeeder` class also has an `Order` property to help determine the order of seeding. It is used for situations where some seeds need to be written to the database before others. The order is in ascending order. The lowest gets executed first. For example, an order of 0 will get executed before 1. 

## Qualify class as a seeder
```
public class MyEntitySeeder : AbstractContextSeeder {

   public override int Order => 0;

   public override void Seed(IServiceScope scope) {
      var context = scope.ServiceProvier.GetService<EntityContext>();
      context.Entity.Add(new Entity());
      context.SaveChanges();
      // Do other stuff
      
   }
}

```

The **AbstractContextSeeder** class tells DbUpdater to attempt to execute all the seed data in your context. Ideally, you will want to place the seeders in the same directory or assembly as the DbContext. DbUpdater will use the context argument to get all the seeders within the assembly of the DbContext.

## Execute DbUpdater with the seed argument
```
ExampleProject.Web.exe -s -c ExampleProject.Web.DataAccessLayer.ExampleContext
// You can add the --migrate flag to also persist existing migrations as well
ExampleProject.Web.exe --seed --migrate -c ExampleProject.Web.DataAccessLayer.ExampleContext
```