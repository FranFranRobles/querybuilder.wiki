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
* MySQL   
* Sqlite   
* Postgres   
* Sql Server   
* Oracle   
* Firebird   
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

`SELECT * FROM "Posts" LIMIT 10 OFFSET 20`

In this documentation, we will display the queries compiled by the SqlServer Compiler only, except for the queries where the output is not the same.

Supporting Legacy SqlServer < 2012
Set the UseLegacyPagination flag to true if you want to target legacy Sql Server.

` var compiler = new SqlServerCompiler {`
     `UseLegacyPagination = true`
 `}`
## Select
Select a single or many columns

`new Query("Posts").Select("Id", "Title", "CreatedAt as Date");`    
`SELECT [Id], [Title], [CreatedAt] AS [Date] FROM [Posts]`    
Note: You can use the as keyword to alias a column in the select list   

Sub query    
Select from a sub query    

`var countQuery = new Query("Comments").WhereColumns("Comments.PostId", "Posts.Id").AsCount();`   

`new Query("Posts").Select("Id").Select(countQuery, "CommentsCount");`    
`SELECT [Id], (SELECT COUNT(*) AS [count] FROM [Comments] WHERE [Comments].[PostId] = [Posts].[Id]) AS [CommentsCount] FROM [Posts]`    
Raw
Your friend when you need the full freedom

`new Query("Posts").Select("Id").SelectRaw("count(1) over(partition by AuthorId) as PostsByAuthor")`   
`SELECT [Id], count(1) over(partition by AuthorId) as PostsByAuthor FROM [Posts]`   

Identify columns and tables inside Raw   
You can wrap your identifier inside [ and ] so they get recognized by SqlKata as an identifier, so we can rewrite the same example above as   

new Query("Posts").Select("Id").SelectRaw("count(1) over(partition by [AuthorId]) as [PostsByAuthor]")
Now AuthorId and PostsByAuthor get wrapped with the compiler identifiers, this is helpful especially for case sensitive engine like PostgreSql.

In SqlServer   
`SELECT [Id], count(1) over(partition by [AuthorId]) as [PostsByAuthor] FROM [Posts]`    

In Postgres    
`SELECT "Id", count(1) over(partition by "AuthorId") as "PostsByAuthor" FROM "Posts"`   

In MySql   
 `` SELECT `Id`, count(1) over(partition by `AuthorId`) as `PostsByAuthor` FROM `Posts` `` 

Expanding Columns Expression (Braces Expansions)    
Starting v1.1.2, you can use the Braces Expansions feature, to select multiple columns at the same time. This will allow  
   you to write the same query in a more compact way.   

`new Query("Users")`   
    `.Join("Profiles", "Profiles.UserId", "Users.Id")`   
    `.Select("Users.{Id, Name, LastName}", "Profiles.{GithubUrl, Website}")`   

Same as writing

`new Query("Users")`   
    `.Join("Profiles", "Profiles.UserId", "Users.Id")`   
    `.Select("Users.Id", "Users.Name", "Users.LastName", "Profiles.GithubUrl", "Profiles.Website")`   

`SELECT [Users].[Id], [Users].[Name], [Users].[LastName], [Profiles].[GithubUrl], [Profile].[Website] FROM [Users]`   
    `JOIN [Profiles] ON [Profiles.UserId] = [Users].[Id]`   
## From
The Query constructor takes an optional parameter to set the from clause

`new Query("Posts");`   
Or you can use the From method to set it   

`new Query().From("Posts");`    
`SELECT * FROM [Posts]`    
Alias
To alias the table you should use the as syntax

`new Query("Posts as p")`   
`SELECT * FROM [Posts] AS [p]`   

From a Sub Query   
You can select from a sub query by passing a Query instance to the From method or you can use the Lambda function overload.    

`var fewMonthsAgo = DateTime.UtcNow.AddMonths(-6);`   
`var oldPostsQuery = new Query("Posts").Where("Date", "<", fewMonthsAgo).As("old");`   

`new Query().From(oldPostsQuery).OrderByDesc("Date");`   
`SELECT * FROM (SELECT * FROM [Posts] WHERE [Date] < '2017-06-01 6:31:26') AS [old] ORDER BY [Date] DESC`   

You can rewrite the same query by using the Lambda function overload   
`new Query().From(q =>`   
    `q.From("Posts").Where("Date", "<", fewMonthsAgo).As("old")`   
`).OrderByDesc("Date");`   

From a Raw expression   
The FromRaw method let you write raw expressions.   

for example in SqlServer you can use the TABLESAMPLE to get a 10% sample of the total rows in the comments table.

    ` var query = new Query().FromRaw("Comments TABLESAMPLE SYSTEM (10 PERCENT)") `   
`SELECT * FROM Comments TABLESAMPLE SYSTEM (10 PERCENT)`   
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