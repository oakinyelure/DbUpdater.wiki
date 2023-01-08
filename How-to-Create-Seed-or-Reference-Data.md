The **DbUpdater.EFCore.CLI** enables you to migrate seed or reference data through the command line as well. The EFCore migration builder has a `HasData()` method. However, the method does not allow for easy customization. Developers often want to perform some extra processing and logic before seeding the database. The migration builder does not allow for such customization unless you create extra scripts and deploy them directly to the database. 
The **DbUpdater.EFCore.CLI** exposes an abstract class that qualifies an object as a seeder class. The `AbstractContextSeeder` class as an abstract Seed method with an IServiceScope argument that can be used to get an instance of the data context if it's in the dependency injection tree. 

## Qualify class as a seeder
```
public class MyEntitySeeder : AbstractContextSeeder {

   public override void Seed(IServiceScope scope) {
      var context = scope.ServiceProvier.GetService<EntityContext>();
      // Do what you want with the context
   }
}

```

## 