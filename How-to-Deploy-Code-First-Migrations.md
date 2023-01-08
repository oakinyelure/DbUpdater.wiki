The **DbUpdater.EFCore.CLI** library enables you to deploy your code first migrations through the command line with just a few simple steps.
- Add your migrations to your project
- Publish your application. 
- On a CMD tool, CD to the root position of your published artifact
- RUN 
```
{YourAssembly}.exe -m -c {ContextName}
```

## Example
### Directory Structure
*Assumes that project name is ExampleProject.Web*
- DataContexts
> - ExampleContext.cs
> - ExampleEntity.cs
- Project.cs

```
// Deployment Command
ExampleProject.Web.exe -m -c ExampleProject.Web.ExampleContext

// The -m argument will trigger a migration
// The -c argument indicates a target data context. You can target multiple data contexts in a project
```
