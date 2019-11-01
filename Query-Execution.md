# Installation 
SqlKata provide an easy way to execute your queries, by using the famous package Dapper.    

Installing Database Providers    
In order to execute the queries, you need to install the needed Drivers for each Database Provider.    

Sql Server    
For Sql Server install System.Data.SqlClient package    

`dotnet add package System.Data.SqlClient   `

Postgre Sql    
For Postgre Sql install Npgsql package    

`dotnet add package Npgsql`   

MySql
For MySql install MySql.Data package

`dotnet add package MySql.Data --version 8.0.9-dmr`

# Setup Your Project
In order to execute the queries, you have to create instances of XQuery, that supports the execution methods.   

XQuery class    
XQuery constructor requires two mandatory parameters, the Database connection (of type IDbConnection) instance and the Compiler instance.    

Note: XQuery extends the Query class and support all methods supported by the later    

`var connection = new MySqlConnection(`    
`    "Host=localhost;Port=3306;User=user;Password=secret;Database=Users;SslMode=None"`    
`);`

`var compiler = new MySqlCompiler();`    

`var users = new XQuery(connection, compiler).From("Users").Limit(10).Get();`    
While this approach works as expected but it becomes easily cumbersome to use on big projects, since you have to keep reference for those required parameters, and on environments using DI containers.    

In these cases it's recommended to use the QueryFactory factory class.    

QueryFactory    
As it's name imply, it helps in creating Executable Queries (XQuery) instances, without the hassle of keeping references for the IDbConnection and the Compiler instances.    


`var connection = new MySqlConnection(`    
`    "Host=localhost;Port=3306;User=user;Password=secret;Database=Users;SslMode=None"`    
`);`   

`var db = new QueryFactory(connection, new MySqlCompiler());`    

`// From now on, you can use the `db.Query()` method`   
`var users = db.Query().From("Users").Get();`   

// or more simpler
`var users = db.Query("Users").Get();`    
Asp.Net Core DI Container   
On Asp.Net core projects, you can setup your container to resolve the needed instances of the factory.   

In Startup.cs    

`services.Add<QueryFactory>(() => {`   

`    // In real life you may read the configuration dynamically`    
`    var connection = new MySqlConnection(`    
`        "Host=localhost;Port=3306;User=user;Password=secret;Database=Users;SslMode=None"`    
`    );`    

`    var compiler = new MySqlCompiler();`    

`    return new QueryFactory(connection, compiler);`    

`});`    
and in the HomeController.cs    


`using SqlKata;`      
`using SqlKata.Execution;`        
`public class HomeController {`        
    `private readonly QueryFactory db;`        
    `public HomeController(QueryFactory db) {`        
        &nbsp; &nbsp;`this.db = db;`       
    `}`     
    `public IActionResult Index() {`    
       &nbsp; &nbsp; `// Here books is of type IEnumerable<dynamic>`        
       &nbsp; &nbsp;`var books = db.Query("Books").Where("IsPublished", true).Get();`    
       &nbsp; &nbsp; `// or IEnumerable<Book> if using the Generic overload`         
       &nbsp; &nbsp; `var books = db.Query("Books").Where("IsPublished", true).Get<Book>();`    
       &nbsp; &nbsp; `return Ok(books);`      
    &nbsp;&nbsp;&nbsp;&nbsp;`}`       
`}`    

# Fetch Records
SqlKata provides the following methods to help executing your queries:    

* Get()
* First()
* FirstOrDefault()
* Paginate()
* Chunk()  
  
Retrieving Records   
By default calling the Get method returns an IEnumerable<dynamic>, giving you the max flexibility    

`var db = new QueryFactory(connection, new SqlServerCompiler());`    

`IEnumerable<dynamic> users = db.Query("Users").Get();`    

However you can use the generic overload when you prefer strong types instead    
`IEnumerable<User> users = db.Query("Users").Get<User>();`    

Getting One Record  
use the First or FirstOrDefault to get the first record of the query   

`var book = db.Query("Books").Where("Id", 1).First<Book>();`   
Note: The First and FirstOrDefault add the Limit(1) clause implicitly to the query, so there is no need to add it by yourself.    

Data Pagination    
To paginate your data, use the Paginate(pageNumber, perPage?) method instead of Get.    

the Paginate method accept two parameters, the page number (1 based) and an optional perPage that defaults to 25, and return an instance of type PaginationResult.    

The PaginationResult expose the Each property that implements the Enumerable interface so you can safely iterate over the returned data.   

`` // users is of type `PaginationResult` ``
`var users = query.Paginate(1, 10);`    

`foreach(var user in users.Each)`   
`{`    
`    Console.WriteLine($"Id: {user.Id}, Name: {user.Name}");`    
`}`    

Next and Previous    
You can call the Next and Previous methods to get the Next/Previous page respectively.    

`var page1 = query.Paginate(1);`    

`foreach(var item in page1.Each)`    
`{`    
`    // print items in the first page`    
`}`    

`var page2 = page1.Next(); // same as query.Paginate(2)`    

`foreach(var item in page2.Each)`    
`{`   
`    // print items in the 2nd page`   
`}`    
Next and Previous Queries    
Sometimes you may need to access the underlying queries for the next and previous methods. Use the NextQuery and  PreviousQuery respectively in this case.    

Accessing the queries can sometime more beneficial if you want more control, i.e. adding additional constraint.     

`var currentPage = query.Paginate(1, 10);`    

`foreach(var item in currentPage.Each)`    
`{`    
`    // print all books in the first page`    
`}`   

`var publishedInPage2 = currentPage.NextQuery().WhereTrue("IsPublished").Get();`     

`foreach(var item in publishedInPage2.Each)`        
`{`   
`    // print published books only in page 2`     
`}`     

Looping over all records example   
This example may not be used in real cases, use the Chunk method instead if you need such functionality   

`var currentPage = db.Query("Books").OrderBy("Date").Paginate(1);`     

`while(currentPage.HasNext)`    
`{`    
`    Console.WriteLine($"Looping over the page: {currentPage.Page}");`   
`    foreach(var book in currentPage.Each)`    
`    {`    
`        // process book`    
`    }`     
`    currentPage = currentPage.Next();`    
`}`    

Data Chunks    
Sometimes you may want to retrieve data in chunks to prevent loading the whole table one time in memory, for this you can use the Chunk method.    

This is useful in situations where you have thousands of records.    

`query.Chunk(100, (rows, page) => {`    
`    Console.WriteLine($"Fetching page: {page}");`    
`    foreach(var row in rows)`    
`    {`    
`        // do something with row`   
`    }`   
`});`    

To stop retrieving chunks simply use the Chunk(int chunkSize, Func<IEnumerable<dynamic>, int, bool> func) overload and return false from the invoked action    

`query.Chunk(100, (rows, page) => {`    
`    // process rows`    
`    if(page == 3) {`    
`        // stop retrieving other chunks`    
`        return false;`    
`    }`    
`    // return true to continue`    
`    return true;`    
`});`    
Execute Raw Statements   
If you want to execute free raw statements, use the QueryFactory.Select and QueryFactory.Statement methods.    

`var users = db.Select("exec sp_get_users_by_date @date", new {date = DateTime.UtcNow});`    
QueryFactory.Statement allows you to execute arbitrary statements like truncate table, create database, etc ...   

`db.Statement("truncate table Users");`
# Query Logging

SqlKata allows you to log your queries by implementing the Logger function on the QueryFactory class.

`var db = new QueryFactory(connection, new SqlServerCompiler());`   

`// Log the compiled query to the console`   
`db.Logger = compiled => {`    
`    Console.WriteLine(compiled.ToString());`    
`};`   

`var users = db.Query("Users").Get();`    
Will print to the console    
`> SELECT * FROM [Users]`   
# Insert / Update / Delete
SqlKata provides the following methods to help with updating/inserting/deleting against your database:

* Update()
* Insert()
* InsertGetId()
* Delete()    

`var db = new QueryFactory(connection, new SqlServerCompiler());`   

Update Existing Data     
`int affected = db.Query("Books").Where("Id", 1).Update(new {`   
`    Price = 18,`   
`    Status = "active",`   
`});`   

Insert One Record    
`int affected = db.Query("Books").Insert(new {`   
`    Title = "Introduction to C#",`    
`    Price = 18,`   
`    Status = "active",`    
`});`    

Insert One Record and get the Inserted Id   
In version 1.1.0 we've added the ability to get the inserted id, in the database.    

`var id = db.Query("Books").InsertGetId<int>(new {`    
`    Title = "Introduction to Dart",`    
`    Price = 0,`   
`    Status = "active"`   
`});`    

Note: Currently this method is able to get the Id for single insert statements. Multiple records is not supported yet.    

Insert Multiple Record    
`var cols = new [] {"Name", "Price"};`    

`var data = new [] {`   
`    new object[] { "A", 1000 },`    
`    new object[] { "B", 2000 },`   
`    new object[] { "C", 3000 },`   
`};`   

`db.Query("Products").Insert(cols, data);`    

Insert From Existing Query
`var articlesQuery = new Query("Articles").Where("Type", "Book").Limit(100);`   
`var columns = new [] { "Title", "Price", "Status" };`    

`int affected = db.Query("Books").Insert(columns, articlesQuery);`   
Delete   
`int affected = db.Query("Books").Where("Status", "inactive").Delete();`