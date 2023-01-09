## Introduction
The **DbUpdater.EFCore.CLI** can deploy and execute SQL scripts on the server. This is ideal for legacy systems that rely on stored procedures, triggers and SQL functions. Developers can also execute scripts generated through `dotnet ef migrations script` as well. The advantage to doing this is that the SQL scripts gets to live in the same code-base as your code. No separate deployment tickets.

## Usage
- Create your SQL scripts and make sure it is added to the build so that the SQL script is always copied during build.
It is good practice to put the scripts in the same folder as their data context. 
- In the deployment directory, run the following commands
```
ExampleProject.Web.exe -c ExampleProject.Web.DataAccessLayer.ExampleContext --scripts script1.sql scriptsdirectory/script1.sql
// Developers can add the --migrate and --seed options as well to seed, perform code-first migration and execute the SQL scripts
ExampleProject.Web.exe -c ExampleProject.Web.DataAccessLayer.ExampleContext --scripts script1.sql scriptsdirectory/script1.sql -s -m
```