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

### Installation    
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
## Compilers
Compilers are the component responsible to transform a Query instance to a SQL string that can be executed directly by the database engine.

Supported compilers
Currently, SqlKata query builder supports natively the following compilers Sql Server, SQLite, MySql, PostgreSql, Oracle and Firebird.

Some noticeable difference
Theoretically the output of different compilers should be similar, this is true for the 80% of the cases, however in some edge cases the output can be very different, for instance take a look how the Limit and Offset clause get compiled in each compiler    

`new Query("Posts").Limit(10).Offset(20);`    

Sql Server   

`SELECT * FROM [Posts] ORDER BY (SELECT 0) OFFSET 20 ROWS FETCH NEXT 10 ROWS ONLY`    

Legacy Sql Server (< 2012)

`SELECT * FROM (`
    `SELECT *, ROW_NUMBER() OVER (ORDER BY (SELECT 0)) AS [row_num] FROM [Posts]`
`) WHERE [row_num] BETWEEN 21 AND 30`   

MySql   

`SELECT * FROM `Posts` LIMIT 10 OFFSET 20`   
PostgreSql

SELECT * FROM "Posts" LIMIT 10 OFFSET 20
In this documentation, we will display the queries compiled by the SqlServer Compiler only, except for the queries where the output is not the same.

Supporting Legacy SqlServer < 2012
Set the UseLegacyPagination flag to true if you want to target legacy Sql Server.

` var compiler = new SqlServerCompiler {`
     `UseLegacyPagination = true`
 `}`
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