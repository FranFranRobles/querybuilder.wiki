# Introduction
An elegant Query Builder and Executor helps you deal with SQL queries in an elegant and predictable way.

Written in C#, the language we all love, you can check the source code on SqlKata on Github

It uses parameter binding technique to protect your application against SQL injection attacks. There is no need to clean strings being passed as bindings.

In addition to protection against SQL injection attacks, this technique speeds up your query execution by letting the SQL engine caches and reuses the same query plan even if the parameters are changed.

`IEnumerable<Post> posts = await db.Query("Posts")`    
    ` .Where("Likes", ">", 10) `      
    ` .WhereIn("Lang", new [] {"en", "fr"})  `     
    ` .WhereNotNull("AuthorId")`      
    ` .OrderByDesc("Date")`      
    ` .Select("Id", "Title")`       
    ` .GetAsync<Post>();`   
      
`SELECT [Id], [Title] FROM [Posts] WHERE `      
  `[Likes] > @p1 AND`      
  `[Lang] IN ( @p2, @p3 ) AND`          
  `[AuthorId] IS NOT NULL`       
`ORDER BY [Date] DESC`      

Installation    
SqlKata is supported on both net fx and netstandard frameworks.

Run the following commands from your terminal to include it in your project.

Using dotnet cli

`dotnet add package SqlKata`   
`dotnet add package SqlKata.Execution`   

Or from the Package Manager Console    

`Install-Package SqlKata`    
`Install-Package SqlKata.Execution`    

# Supported Databases
## MySQL 
## Sqlite
## Postgres
## Sql Server
## Oracle
## Firebird
# Features
## Select
## From
## Where
## String Operations
## Date Operations
## Limit & Offset
## Join
## Group
## Order
## Having
## Union / Except / Intersect
## Common Table Expression(With)
## Useful Methods
## Insert / Update / Delete